# Authentication API 
Chainkit uses JSON Web Tokens (JWT), and you'll authenticate to our token API with a username and password, which will return a JWT that your register, verify, and audit trail API requests will use in an Authorization header.

## Token API

* Create a token for the user that will be passed in to register, verify, and audit trail API calls
* Creating a token requires a POST to the /token endpoint with JSON in the body containing your username and password 

* POST users/tokens
    * Requires username and password
    * Requires password (either plain text or  encoded -- in this doc we'll show plain text but STRONGLY suggest you 
do not pass plain text production passwords)
    * Returns access token, refresh token, and expires in
    * The access token expires in 60 minutes.

### Auth Token Flow

* Using the CURL command
```bash
curl -s -X POST https://api.chainkit.com/token -H \
'Content-Type: application/json' -d '{ \
    "username": "username", \
    "password": "password"
}'
```

  * Sample response contains JSON with the JWT you'll use for requests to the register and verify apis

```json
{
    "expiresIn":"3600",
    "accessToken":"eyJraWQiOiJ6emTux-tYgMzhYwHttvfw",
    "refreshToken":"eyJjdHkiOiJKV1QixZRMd6-k06ryD8wRC0Q8.cIQCg6BpmFIhSIoT-ubOTg"
}
```

# Register API

* POST /register
    * Requires an Authorization: Bearer <token> header
    * Requires JSON in the body of the message
        * Required fields:
            * hash (this is the crypto hash of your data that you wish to register)
            * storage -- options are public (Ethereum), Private (On-Prem Hyperledger), Pencil (High Performance Blockchain) or VMware (Concord)
NOTE: The ETH test net is very slow due to high traffic, and we strongly recommend you only use 'private' storage for testing.
            * Example: { hash: lk334asdjfl3209djalksdf, storage: private }
        * Now support multi chains so storage can be multiple storage types (storage = public, concord, private)
            * For multi chain, the input must be a comma separated.
    * Returns an entity id for the registered hash once it has been stored in the blockchain
        * Tip: Do not lose this entity Id, we recommend storing it along with the metadata of your file or data that you hashed and registered. You'll use this entity Id and a fresh version of the hash to verify the data later.

Sample Register Workflow
* Register a digital entity

    Sample request:

    ```bash
     curl -X POST https://api.chainkit.com/register \
          -H 'Authorization: Bearer tewr6867tre254123gerw...' \
          -d { 'hash' : 'alskdjflaskdf32323', 'storage' : 'private' }
    ```

    Sample response:

    ```json
    {"assetId":"6146776795971847947"}
    ```

    * The path parameter is the hash to register
    * The response is the asset id assigned to that hash
    * This request gets a transaction hash from the transaction receipt after writing into the ether blockchain ('storage = public')


# BulkRegister API

* POST /bulkRegister
    * Requires an Authorization: Bearer <token> header
    * Requires QueryParams:  a list of assets (hash) and a storage (only one storage)
        * Required fields:
            * List of assets(this is a list of the crypto hash of your data that you wish to register)
            * storage -- not multi chain supported, so use only one storage type.\
            NOTE: The ETH test net is very slow due to high traffic.
            * Example:
            `assets={hash1}&assets={hash2}&assets={hash3}&storage={public}`
    * Returns a list of an entity id for the registered hash immediately. Transaction hash in dynamoDB will be updated after transactions go through
        * Tip: Do not lose this entity Ids, we recommend storing it along with the metadata of your file or data that you hashed and registered. You'll use this entity Id and a fresh version of the hash to verify the data later.

Sample Register Workflow
* Register a digital entity

    Sample request:

    ```bash
    curl -X POST \
    https://api.chainkit.com/bulkRegister?assets={$hash1}&assets={$hash2}&assets={$hash3}&storage={public} \
    -H 'Authorization: Bearer tewr6867tre254123gerw...'
    ```

    Sample response: 

    ```6472310544002350978,5649110910991902369,6058080910136885651```

    * The response is a list of the asset ids assigned to that hash
    * This request gets a transaction hash from the transaction receipt after writing into the blockchain (ex: 'storage = public')

# Verify API
* Request format:

    ```bash
    GET https://api.chainkit.com/verify/{{entityId}}?hash={{hash}}&storage={{storage}}
    ```

    * Requires an Authorization: Bearer <token> header
    * Verifies whether or not hash is the same as the stored hash for that entity ID
    * Returns true if the submitted hash for that entity ID matches what was originally registered, or false if there is no match
    * Note: Some hash or digests will put reserved http characters in the hash, which will cause a parsing and validation error. To avoid this, you should urlencode the hash before passing it to the verify API. Reserved characters from RFC 2396 include: `; / ? : @ & = + $`, so if you think your hash might ever contain one of those characters, it's best (and just good practice) to urlencode it before sending it to our verify API.

Sample Verify Workflow
* Verify a hash matches the stored hash for an asset
    * Sample request

    ```bash
       curl -X GET \
       'https://api.chainkit.com/verify/1521192881643?hash=123AB4DF&storage=private' \
       -H 'Authorization: Bearer tewr6867tre254123gerw'
   ```
    * Sample response: `true`
    * The path parameter “1521192881643” in this example is the entity id of the asset to verify
    * The query parameter hash is the value of the hash to verify against the originally stored hash for the provided asset id
    * The Header Authorization: Bearer {{idToken}}  is the token for the authenticated the user attempting to verify the hash.
    * If the provided user has appropriate permissions on an access policy for the provided asset and the provided hash matches the stored hash for the provided asset, returns true
    * If the user does not have appropriate permissions on an access policy for the provided asset or the provided hash does not match the stored hash for the provided asset, returns false
    * If users use the ether then the verify api also get a transaction hash from the transaction receipt.

# BulkVerify API

* GET /bulkVerify\
    `https://api.chainkit.com/bulkVerify/?assets={hash1}&assets={hash2}&assets={hash3}&assetIds={assetId1}&assetIds={assetId2}&assetIds={assetId3}&storage={public}`

    * Requires an Authorization: Bearer <token> header
    * Requires queryParams: a list of assets, a list of assetIds (hash and assetId must be match) and storage
    * Verifies whether or not hash is the same as the stored hash for that entity ID as well as checking if the storage contains the has
    * Returns a list of boolean: true if the submitted hash for that entity ID matches what was originally registered in the storage, or false if there is no match in the storage. If the storage is not matched then returns 'there is no digital asset (6472310544002350978) registered against this public storage'
    * In DB, result = 1 if true, result = 0 if false, and result = 2 if the storage was wrong.

# Sample Verify Workflow

* Verify a hash matches the stored hash for an asset
    * Sample request

        ```bash
        curl -X GET \
             'https://api.chainkit.com/bulkVerify/?assets={hash1}&assets={hash2}&assets={hash3}&assetIds={assetId1}&assetIds={assetId2}&assetIds={assetId3}&storage={public} -H 'Authorization: Bearer tewr6867tre254123gerw...'
        ```

    * Sample response: 

       ```true,false,true```
 
    * In the sample, hash1 and asset id must be match. Users can obtain an asset id from Registration API.
    * The Header `Authorization: Bearer {{accessToken}}`  is the token for the authenticated the user attempting to verify the hash.
    * If the provided user has appropriate permissions on an access policy for the provided asset and the provided hash matches the stored hash for the provided asset, returns **true**
    * If the user does not have appropriate permissions on an access policy for the provided asset or the provided hash does not match the stored hash for the provided asset, returns **false**

# Audit Logs

We're currently working with a number of early users to collect feedback and input for our audit logging features and roadmap. While we capture a tremendous amount of audit trail data, in this release, the API exposes minimal functionality and is essentially a raw export while we better understand the needs of our customers around audit trails. Please send feature suggestions and recommendations for our audit log roadmap to support@chainkit.com 

* GET retrieveAccessLogs
    * Requires an Authorization: Bearer <token> header
    * Returns all access logs, as a list of Access objects

* Access, which has three fields:
    * assetId: The id of the asset that was the subject of this Access
    * timestamp: The timestamp, in milliseconds since the Unix epoch, that the Access was attempted at
    * transactionHash: TransactionHash from the blockchain (only available for ethereum now)

Sample Audit Log API Workflow

* Sample request

    ```bash
    curl -X GET \
      https://api.chainkit.com/logs -H 'Authorization: Bearer tewr6867tre254123gerw'
    ```

* Sample response

    ```json
    [
      {
        "assetId":"6747513168428382018",
        "transactionHash":"0x4f05b0a83493d0cfdf7cc60b04661fdc3a6b6f1de00901908b299ccf102abbcd",
        "Timestamp":"1556926744798"
      }
    ]
    ```

    transactionHash = null when storage is not public.
    * As of now, there are no parameters required but decoding the access token filter with the username and showing this user's results.
    * Failed accesses are flushed to the blockchain immediately. Successful requests are batched and flushed to the blockchain when either enough successful access attempts have accumulated or a defined amount of time has elapsed (currently one minute)
