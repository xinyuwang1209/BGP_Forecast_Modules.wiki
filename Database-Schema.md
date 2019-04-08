## Configuration specification
### Database Schema:

#### roas Schema
* This data comes from the RIPE rpki-validator-3 and is retrieved by the ROAs_Collector module (ROAs_Collector.py)
* roa_id: id of roa in table (primary key)
* roa_prefix: prefix (inet)
* roa_asn: ASN (bigint)
* roa_max_length: max length specified by prefix (integer)
* Create Table SQL commands:
    ```sql
    CREATE TABLE roas (
        roa_id serial PRIMARY KEY,
        roa_asn bigint,
        roa_prefix inet,
        roa_max_length integer
    );
    ```
(Optional:
        roa_created_at TIMESTAMP DEFAULT now() NOT NULL,
        roa_updated_at TIMESTAMP DEFAULT now() NOT NULL
)

#### unique_prefix_origin Schema
* upo_id: id of unique_prefix_origin table (primary key)
* prefix: prefix (cidr)
  * We decide to move from inet to cidr because inet ignores the mask when the length = 32 (in IPv4)
* origin: AS number (bigint)
* invalid_length: (boolean)
* invalid_length: (boolean)
* hijack: whether there exists a suspected attack event (boolean)
* policyid: id of applied policy
* decision: decision made by the policy (smallint)
  * 0 (enforce), 1 (deprefer), 2 (pass), 3 (whitelist)
* as_path: path of the announcement
* time: time_record of the announcement
* Create Table SQL commands:
    ```sql
    CREATE TABLE unique_prefix_origin (
        upo_id serial PRIMARY KEY,
        prefix cidr,
        origin bigint,
        invalid_length boolean default true,
        invalid_asn boolean default true,
        hijack boolean,
        decision smallint,
        next_hop bigint,
        time integer
    );
    ```

#### unique_prefix_origin_wroa Schema
* upow_id: id of unique_prefix_origin_wroa table (primary key)
* prefix: prefix (cidr)
* origin: AS number (bigint)
* invalid_length: (boolean)
* invalid_length: (boolean)
* hijack: whether there exists a suspected attack event (boolean)
* policyid: id of applied policy
* decision: decision made by the policy (smallint)
  * 0 (enforce), 1 (deprefer), 2 (pass), 3 (whitelist)
* as_path: path of the announcement
* time: time_record of the announcement
* Create Table SQL commands:
    ```sql
    CREATE TABLE unique_prefix_origin_wroa (
        upo_id serial PRIMARY KEY,
        prefix cidr,
        origin bigint,
        invalid_length boolean default true,
        invalid_asn boolean default true,
        hijack boolean,
        decision smallint,
        next_hop bigint,
        time integer
    );
    ```


#### unique_prefix_origin_history Schema
* upoh_id: id of unique_prefix_origin_history table (primary key)
* prefix: prefix (cidr)
* origin: AS number (bigint)
* first_seen: epoch (bigint)
* time: time_record of the announcement
* Create Table SQL commands:
    ```sql
    CREATE TABLE unique_prefix_origin_wroa (
        upo_id serial PRIMARY KEY,
        prefix cidr,
        origin bigint,
        invalid_length boolean default true,
        invalid_asn boolean default true,
        hijack boolean,
        decision smallint,
        next_hop bigint,
        time integer
    );
    ```

#### what_if_analysis Schema
* This data is retrieved by the Conflict_Identifier (Conflicted_Identifier.py and Whatif_Analysis.py)
* wia_id : id of what_if analysis table (primary key)
* hijack: the total number of announcements with suspected attack records (labeled as "real conflicted announcements")
* n_true_positive: the total number of real conflicted announcements enforced or preferred
    * n_true-positive rate can be calculated by ```math $`\frac{wi\_true_positive}{(wi\_invalid -  wi\_attack/)} `$```
* n_false_positive: total number of non-real conflicted announcements enforeced or deprefered
    * n_false-positive rate can be calculated by $`\frac{wi\_false\_positive}{(wi\_invalid -  wi\_attack/)}`$
* n_true_negative: total number of real conflicted announcements passed or whitelisted
    * n_true_negative rate can be calculated by $`\frac{wi\_true\_negative}{wi\_attack}`$
* n_false_negative: total number of non-real conflicted announcements passed or whitelisted
    * n_false_negative rate can be calculated by $`\frac{wi\_false\_negative}{wi\_attack}`$
  * Create Table SQL commands:
    ```sql
    CREATE TABLE what_if_analysis (
        wia_id serial PRIMARY KEY,
        asn bigint,
        n_anno integer,
        n_invalid integer,
        n_hijack integer,
        n_true_positive integer,
        n_false_positive integer,
        n_true_negative integer,
        n_false_negative integer
    );
    ```