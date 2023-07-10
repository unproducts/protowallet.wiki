## Introduction
Protowallet is an expense tracking application. Thus, it's core feature is (you might have guessed it) tracking expenses. Currently application has not grown too big and is quite simple. Just two points mentioned below will give you a fairly good insight.
- Expenses are recorded into `Transaction` and entire system is built around it.
- Entire data is loaded into memory during start of application and "synced" to file system periodically.

### Data management
We use [LokiJS](https://github.com/techfort/LokiJS) as the in-memory datastore and leverage different adapters based on use case to save data to a persistent place. We use,
- [IndexedDB Adapter](https://github.com/techfort/LokiJS/blob/master/src/incremental-indexeddb-adapter.js) to store data in browser's IndexedDB.
- [FS Adapter](https://github.com/techfort/LokiJS/blob/master/src/loki-crypted-file-adapter.js) to store data on disc encrypted.