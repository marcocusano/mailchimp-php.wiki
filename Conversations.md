[Conversation tracking](https://mailchimp.com/help/set-up-and-use-conversations/?_ga=2.142271217.2109103.1560505966-781394581.1560074219) is a paid feature that lets you view subscribers’ replies to your campaigns in your Mailchimp account.

## createMessage
Post a new message to a conversation.

```PHP
$params = array(
    "from_email" => "sender@email.xyz",
    "subject" => "Your Subject here",
    "message" => "Your message description here",
    "read" => Boolean
);
$mailchimp->conversations->createMessage("CONVERSATION_ID", $params);
```

***

## get
Get a list of conversations for the account: Get a list of conversations or get information about a conversation by sending a `CONVERSATION_ID`.

```PHP
// Send a CONVERSATION_ID if you are looking for a specific conversation instead of a list of conversations.
$mailchimp->conversations->get("CONVERSATION_ID");
```

***

## getMessages
Get messages from a specific conversation: Get conversation messages or get a specific conversation message by sending a `MESSAGE_ID`

```PHP
// CONVERSATION_ID is required
// MESSAGE_ID is an optional parameter, if you are looking for a specific message instead of a list of messages in a conversation.
$mailchimp->conversations->getMessages("CONVERSATION_ID", "MESSAGE_ID");
```