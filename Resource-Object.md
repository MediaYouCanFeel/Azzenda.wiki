[Azzenda](/MediaYouCanFeel/Azzenda/)'s Resource Objects are managed through the [Inventory](/MediaYouCanFeel/Azzenda/wiki/Inventory) [module](/MediaYouCanFeel/Azzenda/wiki/Modules).

The "Resource" object contains the following fields:

Name | Type | Required | Description
---|---|---|---
`name` | _String_ | Yes | The name of the resource ("Canon EOS 70D", etc.)
`description` | _String_ | Yes | Description of the resource ("DSLR camera for video + photo")
`value` | _Double_ | Yes | Monetary cost to replace item ("$949.00")
`quantity` | _Integer_ | Yes | Number of items in the inventory ("1")
`dateAcquired` | _Date_ | Yes | Date item was acquired
`owner` | _User_ | No | If no User selected, defaults to Organization ownership
`packages` | _[Package](/MediaYouCanFeel/Azzenda/wiki/Package-Object)[]_  | No | List of all Packages item is in
`upcomingEvents` | _[Event](/MediaYouCanFeel/Azzenda/wiki/Events)[]_ | No | List of all upcoming events item is needed for
`pastEvents` | _[Event](/MediaYouCanFeel/Azzenda/wiki/Events)[]_ | No | List of all past events item was used for