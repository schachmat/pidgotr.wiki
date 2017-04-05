On this page the meaning of the icons used in the Pidgin-GOTR plugin is explained.

# Icons next to Messages

* ![green lock](https://github.com/schachmat/pidgotr/raw/gh-pages/icons/green.png) This icon is displayed with messages that have been encrypted with GOTR. It will appear on messages you sent as well as on messages you received from other chat participants using the Pidgin-GOTR plugin.

* ![gray lock with red cross](https://github.com/schachmat/pidgotr/raw/gh-pages/icons/red.png) This icon is displayed with messages which have not been encrypted with GOTR. It will also appear on historic messages resent by the conference server when you join a chat room.

* ![gray lock with red question mark](https://github.com/schachmat/pidgotr/raw/gh-pages/icons/yellow.png) This icon is displayed with messages where we can't determine the origin. These are mostly informational system messages like "Alice is now known as Bob" or "Charlie joined the chat room".

# Icons used with the GOTR Button

In the chat window of a group chat above the input field and to the right hand side you will see the GOTR button. It has several states explained here:

* ![button active](https://github.com/schachmat/pidgotr/raw/gh-pages/icons/btn-active.png) This means that GOTR is enabled and active in the current chat room. At least one other chat participant has GOTR enabled and you are ready to send encrypted messages.

* ![button empty](https://github.com/schachmat/pidgotr/raw/gh-pages/icons/btn-active-empty.png) This means that GOTR is enabled and active in the current chat room. However, no other participant supports GOTR and thus messages you send will not be encrypted.

* ![button yellow dot](https://github.com/schachmat/pidgotr/raw/gh-pages/icons/btn-kex.png) This means that the GOTR key exchange is currently in progress. Messages will not be encrypted if you send them before this is finished. You can initiate a new key exchange by right-clicking the GOTR button and selecting the `Rekey` option, but this is only for the most paranoid users.

* ![button inactive](https://github.com/schachmat/pidgotr/raw/gh-pages/icons/btn-inactive.png) This means that GOTR is currently inactive. Messages will be sent unencrypted until you reactivate GOTR again. You can toggle between the `active` and `inactive` states by left-clicking the GOTR button once.
 