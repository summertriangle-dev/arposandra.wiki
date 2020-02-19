## Skyfarer only

AS_ASSET_ADDR: Interface address for the asset server.

AS_ASSET_PORT: Port for the asset server.

## Captain only

AS_WEB_ADDR: Interface address for the web server.

AS_WEB_PORT: Port for the web server.

AS_GIT_REVISION: Displays in the footer. This is normally set with the AS_GIT_REVISION docker build arg.

AS_HOST_ID: Displays in the footer. Otherwise functionally meaningless.

AS_POSTGRES_DSN: Connection string for Postgres server. Something like `postgres://postgres:example@arposandra_db_1/postgres`.

AS_TLINJECT_SECRET: Used to validate TLInject strings. Unlike AS_ASSET_JIT_SECRET, it is not restricted to hex characters.

## Both

AS_DATA_ROOT: Path to a server-specific astool data directory. This contains the masters and cache directory (the contents of those directories is describe [here](https://howler.kirara.ca/services/astool/src/branch/master/karstool.py#L5)).

AS_DEV: 0 or 1, specifies whether tornado's debug/autoreload mode is enabled. Also controls whether to load JS from static or webpack-dev-server on localhost:5002.

AS_ASSET_JIT_SECRET: Hex string, case insensitive. The HMAC key to use for generating asset URLs. This must be the same on both Captain and Skyfarer configs, or else images will not load properly.

ASTOOL_STORAGE: See astool's documentation. Used by some things in the utils image.

AS_CANONICAL_REGION: A string in the format [astool_region_id]:[language_code] (e.g. `"jp:ja"`) that defines the canonical data source for the server. 

AS_EXTRA_DICTIONARIES: A list of tuples in the format [astool_region_id]:[language_code]:[alternative_name], separated by ";" (e.g. `"en:en:English (Official);en:zh-TW:Traditional Chinese (Official)"`). It defines the alternative dictionaries the server can use. Note that the last field may contains spaces and also colons; they don't have to be escaped.
