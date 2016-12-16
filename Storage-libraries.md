These libraries allow you to persist data across browser sessions. Usually they use HTML5 Local Storage and some other tech as fallback.

See [Bower search for Store](http://bower.io/search/?q=store) for a list of client-side storage utilities wrapped as a Bower component and which will remain more up-to-date than this list.

* [Rhaboo](http://rhaboo.org) - Makes JS objects persistent directly. Just replace occurences of a.b=c with a.write('b',c). Nested objects and array operations supported. Fast because not just stringify/parse. Only relies on localStorage.
* [AmplifyJS](http://amplifyjs.com/api/store/) - supports IE 5+, Firefox 2+, Safari 4+, Chrome, Opera 10.5+, iPhone 2+, Android 2+ and provides a consistent API to handle storage cross-browser.
* [Store.js](https://github.com/marcuswestin/store.js) - supports IE6+, Firefox 2+, Safari 4+, Chrome 4+, Opera 10.5+ and has a consistent, simple API for handling storage on different browsers.
* [JayData](https://github.com/jaydata/jaydata ) - Official site: http://jaydata.org - jayData is a standards-based, cross-platform Javascript library and a set of practices to access and manipulate data from various online and offline sources.
* [Data.js](http://substance.io/#michael/data-js) - Data Manipulation and Graph Persistence for Node.js and the Browser.
* [Kizzy](https://github.com/ded/Kizzy)
* [PersistJS](http://pablotron.org/software/persist-js/)
* [jStorage](http://www.jstorage.info/)
* [Lawnchair](http://westcoastlogic.com/lawnchair/) - Sorta like a couch except smaller and outside, also, a client side JSON document store. Perfect for webkit mobile apps that need a lightweight, simple and elegant persistence solution.
* [Artemia](https://github.com/k33g/artemia) - Artemia is a clientside JSON document store like Lawnchair (in the way of CouchDb). It's very very (and very) inspired by Lawnchair (he copy many aspects, normal, i love Lawnchair) but has some specific features (like modules).
* [TaffyDB](http://taffydb.com/)
* [meelo-store](http://rudasn.github.com/meelo-store/)
* [Gazel](http://gazeljs.org/)
* [PouchDB](https://github.com/daleharvey/pouchdb) - Portable implementation of CouchDB
* [BankersBox](https://github.com/twilio/BankersBox) - A redis-like wrapper for javascript data storage using localStorage as the default persistent data-store.
* [lostorage.js](https://github.com/js-coder/lostorage.js)
* [sql.js](https://github.com/kripken/sql.js) - SQLite realisation on JS
* [PocketJS](https://www.npmjs.com/package/pocketjs) - Blazing fast & Lightweight. Supports localStorage, IndexedDB, WebSQL & SQlite cordova plugin.


In addition you might want to check out [filer](https://github.com/ebidel/filer.js). It wraps [HTML5 Filesystem API](http://dev.w3.org/2009/dap/file-system/pub/FileSystem/). See also [this article](http://ericbidelman.tumblr.com/post/14866798359/introducing-filer-js).