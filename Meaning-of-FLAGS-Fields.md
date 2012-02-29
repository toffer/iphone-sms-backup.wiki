Meaning of FLAGS Fields in Message Table
========================================

*(This is a WORK IN PROGRESS)*

The 2 different `*flags` fields show us whether a message was sent or received.

  * SMS messages use `flags`.
  * iMessages use `madrid_flags`.

## SMS messages: `flags`

Possible values for `flags`:

    Value    Binary Value            Meaning
    ------   ---------------------   -------
         0                       0   It's an iMessage. (See `madrid_flags` field.)
         2                      10   Message received by iPhone from address
         3                      11   Message sent from iPhone to address
        35                  100011   ?? (MMS message?)
    
## iMessage Messages: "madrid_flags"

The `madrid_flags` field shows whether iMessage message was sent or received by the iPhone, among other things.

Figuring out the meaning of all the flags is still a *work in progress*. My own personal messages database contains 6 distinct values for `madrid_flags` (so far).  The meaning of these flags is as below.  The [ROOT MX127][1] site contains a great [analysis of the iphone database][2], which explains many of the flags.

### Sent Messages

    Value    Binary Value            Meaning
    ------   ---------------------   -------
     36869     1001 0000 0000 0101   Sent from iPhone to SINGLE PERSON (address)
    102405   1 1001 0000 0000 0101   Sent to SINGLE PERSON (text contains email, phone, or url)
     32773     1000 0000 0000 0101   Sent from iPhone to GROUP
     98309   1 1000 0000 0000 0101   Sent to GROUP (text contains email, phone or url)
    
### Received Messages

    Value    Binary Value            Meaning
    ------   ---------------------   -------
     12289     0011 0000 0000 0001   Received by iPhone
      4097     0001 0000 0000 0001   Received by iPhone (unread)
     77825   1 0011 0000 0000 0001   Received (text contains email, phone, or url)
    
### Unknown values

    Value    Binary Value            Meaning
    -----    ---------------------   -------
     45061     1011 0000 0000 0101   ??
    110597   1 1011 0000 0000 0101   ??
    
These unknown values are discussed in the above-mentioned [iphone database analysis][2], but I'm not sure on their meaning, since I don't understand the original Japanese, and the Google translation isn't clear.  Plus, I don't see them in my database.
    
I originally thought these values would mean "Received from Group Chat", but for all received messages in my database, the `madrid_flags` field is the same for single person message and group chats.


[1]: http://d.hatena.ne.jp/sak_65536/
[2]: http://d.hatena.ne.jp/sak_65536/20111017/1318829688
[3]: http://d.hatena.ne.jp/sak_65536/20111017/1318829688