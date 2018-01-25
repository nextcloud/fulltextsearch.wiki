Some apps in Nextcloud are generating content that you might want to make search-able for users.   
Full text search allows any developer to easily index this content and integrate a search bar to the app.   
We will call '**Provider**' (or '**Content Provider**') the concept of feeding Full text search with content. 

_Note: The **Provider** can be integrated into your app or, with enough event dispatcher and hooks, be a standalone app. (like Files_FullTextSearch)_


### info.xml

To let _Full text search_ knows about your **Provider**, add those line to your _appinfo/info.xml_
```
 	<fulltextsearch>
 		<provider>OCA\YourNameSpace\Provider\MyProvider</provider>
 	</fulltextsearch>
```



### The index

MyProvider is a class that implements OCA\FullTextSearch\IFullTextSearchProvider

```
<?php

namespace OCA\YourNameSpace\Provider;

use OCA\FullTextSearch\IFullTextSearchProvider;

class MyProvider implements IFullTextSearchProvider {
   [...]
}
```

_documentation on its way_


### The search

_documentation on its way_
