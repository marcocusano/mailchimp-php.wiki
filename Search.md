[Search all of an account’s campaigns](https://mailchimp.com/help/search-for-campaigns-and-contacts-in-your-account/?_ga=2.104581059.2109103.1560505966-781394581.1560074219) for the specified query terms or [search the account or a specific list for members](https://mailchimp.com/help/search-for-campaigns-and-contacts-in-your-account/?_ga=2.116966085.2109103.1560505966-781394581.1560074219) that match the specified query terms.

## campaigns
Search all campaigns for the specified query terms.

```PHP
$params = array(
    "fields" => { ... },
    "exclude_fields" => { ... },
    "query" => "The search query used to filter results."
);
$mailchimp->search->campaigns($params);
```

***

## members
Search for list members. This search can be restricted to a specific list, or can be used to search across all lists in an account.

```PHP
$params = array(
    "fields" => { ... },
    "exclude_fields" => { ... },
    "query" => "The search query used to filter results.",
    "list_id" => "YOUR_LIST_ID"
);
$mailchimp->search->members($params);
```