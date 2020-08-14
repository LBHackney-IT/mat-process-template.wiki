# Schemas

Each data source or API that the apps use requires a schema that is then used throughout the app, and with the IndexDB client database.

These are:

- `ProcessDatabaseSchema.ts`
- `ResidentDatabaseSchema.ts`
- `ExternalDatabaseSchema.ts`

The `ProcessDatabaseSchema` is used with the Processes API.
The `ResidentDatabaseSchema` is **also used with the Processes API**.
The `ExternalDatabaseSchema` is used with the `/v1/Contacts/GetContactsByUprn` and `/v1/Accounts/AccountDetailsByContactId` endpoints from the MaT API.

You can see that the schemas are split across multiple data sources.

## Modifying schemas

It is possible that you need to update one of these schemas. Either to rename something or to add new items. If that happens, there are a few things that need to be done:

### If you are adding a new item to the IndexDB store /schema

This is the more simple than the alternative

1. increment the value of the current schema version in `mat-process-{appName}/storage/databaseSchemaVersion.ts`
2. create a new file in the relevant directory, for example `./storage/migrations/process/from{x}.ts` where you update the relevant store
  
Below is an example from the THC project. It adds a new `tenantsPresent` table in the process IndexDB store.

```js
// e.g. mat-process-thc/storage/migrations/schema/process/from2.ts
import { Upgrade } from "remultiform/database";
import ProcessDatabaseSchema from "../../../ProcessDatabaseSchema";

export default (upgrade: Upgrade<ProcessDatabaseSchema["schema"]>): void => {
  upgrade.createStore("tenantsPresent");
};
```

3. you also need to modify the `index.ts` file in that directory like so:

```js
// e.g mat-process-thc/storage/migrations/schema/process/index.ts
// This would put
import { Upgrade } from "remultiform/database";
import ProcessDatabaseSchema from "../../../ProcessDatabaseSchema";
import from0 from "./from0";
import from1 from "./from1";
import from2 from "./from2";

export default {
  0: from0,
  1: from1,
  2: from2,
} as {
  [n: number]:
    | ((upgrade: Upgrade<ProcessDatabaseSchema["schema"]>) => void)
    | undefined;
};

```

### If you are modifying an existing item in the schema

1. increment the value of the current schema version in `mat-process-{appName}/storage/databaseSchemaVersion.ts`

## Migrations

This may be useful
https://github.com/LBHackney-IT/mat-process-template/blob/master/storage/migrations/data/migrateData.ts
