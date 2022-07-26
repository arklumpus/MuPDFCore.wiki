PDF documents can be protected with a password. This can be done in two ways: by _encrypting_ the document with a **user password**, or by _restricting_ some operations using an **owner password**.

If the document is encrypted with a user password, it cannot be opened without supplying the password (which is necessary to decrypt the contents of the document).

An owner password can instead be set to restrict certain kinds of operations (e.g., copying text, printing, or editing the document). The document can still be opened without this password, but the relevant operations cannot be performed. An important note is that these restrictions must be implemented by the client (i.e. the PDF viewer program), which must not allow the user to perform a restricted operation without supplying the relevant password. As a result, this approach is not particularly safe, as there is nothing preventing a program from ignoring these restrictions entirely.

Since version 1.6.0, MuPDFCore can be used to open password-protected document (both encrypted documents and restricted documents). When opening a document that may be encrypted or restricted, you should check the `EncryptionState` and `RestrictionState` properties of the `MuPDFDocument` object to determine whether the document is encrypted/restricted. If it is, you can use the `TryUnlock` method to supply a password to unlock the document (perhaps after obtaining it from the user).

### Encrypted documents

The `EncryptionState` property of the `MuPDFDocument` class can have three values:

* The `Unencrypted` value means that the document is not encrypted at all. No password is necessary to open it.
* The `Encrypted` value means that the document is encrypted, and the user password is necessary to open and render it.
* The `Unlocked` value means that the document was encrypted and the correct user password has been used to decrypt and unlock it.

If you attempt to access any page of a document whose `EncryptionState` is `Encrypted`, an exception will be raised. To unlock the document, you can use the `TryUnlock` method. This method will return `true` if the password is correct, or `false` if it is incorrect. An overload of this method also accepts an `out` parameter of type `PasswordTypes`, which can be used to determine which password has been supplied or which password is needed (depending on the return value of the method), according to the following criteria:

* If `TryUnlock(password, out passwordType)` returns `true`:
  * If `passwordType == PasswordTypes.None`, the password may or may not be correct; in any case, the document was not encrypted or restricted, or it had already been unlocked with the correct password.
  * If `passwordType == PasswordTypes.User`, the `password` that was supplied was the user password; the document's `EncryptionState` should now be `Unlocked`, while the `RestrictionState` has not changed.
  * If `passwordType == PasswordTypes.Owner`, the `password` that was supplied was the owner password; the document's `RestrictionState` should now be `Unlocked`, while the `EncryptionState` has not changed.
  * If `passwordType == (PasswordTypes.User | PasswordTypes.Owner)`, the `password` that was supplied corresponds to both the user and owner password for the document; both the `RestrictionState` and the `EncryptionState` should now be `Unlocked`.

* If `TryUnlock(password, out passwordType)` returns `false`, the `password` that was supplied was incorrect and:
  * If `passwordType == PasswordTypes.User`, the document is encrypted and a user password is required to unlock it.
  * If `passwordType == PasswordTypes.Owner`, the document is restricted and a user password is required to unlock it.
  * If `passwordType == (PasswordTypes.User | PasswordTypes.Owner)`, the document is both restricted and encrypted, and both a user password and an owner password are required to unlock it.

In summary, to make sure that your application works correctly with encrypted documents, you need to:
1. Check the document's `EncryptionState` to determine whether the document is encrypted.
2. If it is, use the `TryUnlock` method to supply the password.
3. Check the return value of the `TryUnlock` method and the output value of the `passwordType` parameter to determine whether the document has been successfully unlocked. Alternatively, you can check again the `EncryptionState`.

The following code shows how to consider all cases:

```CSharp
MuPDFContext context = new MuPDFContext();

//Create a new document.
MuPDFDocument document = new MuPDFDocument(context, "path/to/file.pdf");

//Check if the document is encrypted.
if (document.EncryptionState == EncryptionState.Encrypted)
{
    //The document is encrypted: we need a password to decrypt it.
    string password = ... //Ask the user for the password.

    bool success;

    if (string.IsNullOrEmpty(password))
    {
        //The user did not provide a password. The document cannot be opened.
        success = false;
    }
    else
    {
        //The user provided a password. Try unlocking the document with the password.
        bool unlockResult = document.TryUnlock(password, out PasswordTypes pswType);

        //Check if the password is correct.
        if (unlockResult)
        {
            //The password is correct.

            //Check that the user provided the user password (and not the owner password) and that the document
            //is thus unlocked.
            if (pswType.HasFlag(PasswordTypes.User) && document.EncryptionState == EncryptionState.Unlocked)
            {
                //All is fine.
                success = true;
            }
            else
            {
                //The user provided the owner password instead of the user password. The document cannot be opened.
                success = false;
            }
        }
        else
        {
            //The user provided an incorrect password. The document cannot be opened.
            success = false;
        }
    }

    if (success)
    {
         //If the document has been unlocked, nothing else needs to be done: rendering methods will work normally,
         //as if it was never password-protected.
    }
    else
    {
        //If the document could not be unlocked, you need to do something (e.g., ask the user for the password
        //again): rendering methods will fail, throwing a DocumentLockedException.
    }
}
```

### Restricted documents

Similar to encrypted documents, the `RestrictionState` property of the `MuPDFDocument` class can have three values:

* The `Unrestricted` value means that the document is not restricted at all. No password is necessary to unlock it.
* The `Restricted` value means that the document is restricted, and the owner password is necessary to remove the restrictions.
* The `Unlocked` value means that the document was restricted and the correct owner password has been used to unlock it.

Unlike encrypted document, everything will work as normal even when the document is in the `Restricted` state. It is up to your application to enforce any restrictions requested by the document file. You can check which restrictions should be enforced by looking at the `Restrictions` property of the `MuPDFDocument`:

* If `document.Restrictions == DocumentRestrictions.None` the document does not have any restriction (i.e., `RestrictionState` should be `Unrestricted`).
* If `document.Restrictions.HasFlag(DocumentRestrictions.Print)`, printing the document is restricted. This means that if your application allows users to print documents, you should only let them do this after they have provided the correct owner password.
* If `document.Restrictions.HasFlag(DocumentRestrictions.Copy)`, copying text from the document is restricted. This means that if your application allows users to select and copy text, you should only let them do this after they have provided the correct owner password.
* If `document.Restrictions.HasFlag(DocumentRestrictions.Edit)`, editing the document is restricted. This means that if your application allows users to edit documents (e.g. by filling in forms), you should only let them do this after they have provided the correct owner password.
* If `document.Restrictions.HasFlag(DocumentRestrictions.Annotate)`, annotating the document is restricted. This means that if your application allows users to annotate documents (e.g. by digitally signing them), you should only let them do this after they have provided the correct owner password.

To correctly deal with restrictions, you should follow a similar workflow as for encrypted documents. Anytime the user attempts to perform an operation that is potentially restricted (e.g., copying text from the document), you need to:

1. Check whether the operation is actually restricted.
2. If the operation is restricted, check the `RestrictionState` to determine whether the document is still `Restricted` or if it has already been `Unlocked` with the owner password.
3. If it is `Restricted`, use the `TryUnlock` method to supply the owner password.
4. Check the return value of the `TryUnlock` method and the output value of the `passwordType` parameter to determine whether the document has been successfully unlocked. Alternatively, you can check again the `RestrictionState`.

The following code shows how to consider all cases:

```CSharp
MuPDFContext context = new MuPDFContext();

//Create a new document.
MuPDFDocument document = new MuPDFDocument(context, "path/to/file.pdf");

bool success = true;

// Assume that the user has tried to copy text from the document.
// Check whether copying text is a restricted operation.
if (document.Restrictions.HasFlag(DocumentRestrictions.Copy))
{
    //Copying from the document is restricted: we need a password to unlock the document.
    string password = ... //Ask the user for the password.

    if (string.IsNullOrEmpty(password))
    {
        //The user did not provide a password. The operation should not be allowed.
        success = false;
    }
    else
    {
        //The user provided a password. Try unlocking the document with the password.
        bool unlockResult = document.TryUnlock(password, out PasswordTypes pswType);

        //Check if the password is correct.
        if (unlockResult)
        {
            //The password is correct.

            //Check that the user provided the owner password (and not the user password) and that the document
            //is thus unlocked.
            if (pswType.HasFlag(PasswordTypes.Owner) && document.RestrictionState == RestrictionState.Unlocked)
            {
                //All is fine.
                success = true;
            }
            else
            {
                //The user provided the user password instead of the owner password. The operation should
                //not be allowed.
                success = false;
            }
        }
        else
        {
            //The user provided an incorrect password. The operation should not be allowed.
            success = false;
        }
    }
}

if (success)
{
    //In this case, the document was not restricted, or the restrictions have been lifted with the owner password.

    //Allow the user to copy the text.
}
else
{
    //In this case, copying text from the document is a restricted operation that should not be performed.
    //Note that if you do not care about complying with the PDF specification, nothing prevents you from allowing
    //the user to copy text even in this case - no exception will be thrown and everything will work fine.
}
```