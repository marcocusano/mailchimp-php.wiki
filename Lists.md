Your Mailchimp list, also known as your audience, is where you store and manage all of your contacts. [Learn how to get started](https://mailchimp.com/help/getting-started-audience/?_ga=2.180404964.2109103.1560505966-781394581.1560074219).

## create
Create a new list in your Mailchimp account.

```PHP
$params = array(
    "name" => "The name of the list.",
    "contact" => { ... },
    "permission_reminder" => "The permission reminder for the list.",
    "use_archive_bar" => "Whether campaigns for this list use the Archive Bar in archives by default.",
    "campaign_defaults" => { ... },
    "notify_on_subscribe" => "to@email.xyz",
    "notify_on_unsubscribe" => "to@email.xyz",
    "email_type_option" => ""
    ...
);
$mailchimp->lists->create($params);
```

***

## subscribe
Add a new member to the list. (Also called `createMember`)

```PHP
$params = array(
    "email_address" => "subscriber@email.xyz",
    "email_type" => "html/text",
    "status" => "subscribed/unsubscribed/cleaned/pending",
    ...
);
$mailchimp->lists->subscribe("LIST_ID", $params);
```

***

## delete
Delete a list from your Mailchimp account. If you delete a list, you’ll lose the list history—including subscriber activity, unsubscribes, complaints, and bounces. You’ll also lose subscribers’ email addresses, unless you [exported and backed up your list](https://mailchimp.com/help/view-or-export-a-list/?_ga=2.82453205.2109103.1560505966-781394581.1560074219).

```PHP
$mailchimp->lists->delete("LIST_ID");
```

***

## unsubscribe
Delete a member from a list.

```PHP
$mailchimp->lists->unsubscribe("LIST_ID", "MEMBER_ID");
```

***

## edit
Update the settings for a specific list.

```PHP
$params = array( ... );
$mailchimp->lists->edit("LIST_ID", $params);
```

***

## get
Get information about all lists in the account: Get information about all lists or get information about a specific list.

```PHP
// Send LIST_ID if you are looking for a specific list instead of the all lists.
$mailchimp->lists->get("LIST_ID");
```