# Authentication API 
PencilDATA uses JSON Web Tokens (JWT), and you’ll authenticate to our token API with a username and password, which will return a JWT that your register, verify, and audit trail API requests will use in an Authorization header.

## Log in and get an API token

* Create a token for the user that will be passed in to register, verify, and audit trail API calls
* Creating a token requires a POST to the /token endpoint with JSON in the body containing your username and password 

* POST users/tokens
    * Requires username and password
    * Requires password (either plain text or  encoded -- in this doc we’ll show plain text but STRONGLY suggest you 
do not pass plain text production passwords)
    * Returns access token, refresh token, and expires in
    * The access token expires in 60 minutes.

Sample Auth token request
* Using the CURL command
`curl -s -X POST https://api.chainkit.com/token  -H \
'Content-Type: application/json' -d '{ \
    "username": "username", \
    "password": "password"
}'
`

    * Sample response contains JSON with the JWT you’ll use for requests to the register and verify apis
`{"expiresIn":"3600","accessToken":"eyJraWQiOiJ6emTux-tYgMzhYwHttvfw","refreshToken":"eyJjdHkiOiJKV1QixZRMd6-k06ryD8wRC0Q8.cIQCg6BpmFIhSIoT-ubOTg"}`

# Registration API

* POST /register
    * Requires an Authorization: Bearer <token> header
    * Requires JSON in the body of the message
        * Required fields:
            * hash (this is the crypto hash of your data that you wish to register)
            * storage -- options are public (ethereum/test net) or private (hyperledger provided by PencilDATA for testing, or your private/permissioned blockchain in production deployments)
NOTE: The ETH test net is very slow due to high traffic, and we strongly recommend you only use ‘private’ storage for testing.
            * Example: { hash: lk334asdjfl3209djalksdf, storage: private }
        * Now support multi chains so storage can be multiple storage types (storage = public, concord, private)
            * For multi chain, the input must be a comma separated.
    * Returns an entity id for the registered hash once it has been stored in the blockchain
        * Tip: Do not lose this entity Id, we recommend storing it along with the metadata of your file or data that you hashed and registered. You’ll use this entity Id and a fresh version of the hash to verify the data later.

Sample Register Workflow
* Register a digital entity\
    Sample request:\
    `curl -X POST https://api.chainkit.com/register -H 'Authorization: Bearer tewr6867tre254123gerw...' -d { ‘hash’ : ‘alskdjflaskdf32323’, ‘storage’ : ‘private’ }`\

    Sample response: `1521192881643`\
    * The path parameter is the hash to register
    * The response is the asset id assigned to that hash
    * This request gets a transaction hash from the transaction receipt after writing into the ether blockchain (‘storage = public’)


# BulkRegistration API

* POST /bulkRegister
    * Requires an Authorization: Bearer <token> header
    * Requires QueryParams:  a list of assets (hash) and a storage (only one storage)
        * Required fields:
            * List of assets(this is a list of the crypto hash of your data that you wish to register)
            * storage -- not multi chain supported, so use only one storage type.\
            NOTE: The ETH test net is very slow due to high traffic.
            * Example:\
            assets={hash1}&assets={hash2}&assets={hash3}&storage={public}
    * Returns a list of an entity id for the registered hash immediately. Transaction hash in dynamoDB will be updated after transactions go through
        * Tip: Do not lose this entity Ids, we recommend storing it along with the metadata of your file or data that you hashed and registered. You’ll use this entity Id and a fresh version of the hash to verify the data later.

Sample Register Workflow
* Register a digital entity\
    Sample request:\
    `curl -X POST https://api.chainkit.com/bulkRegister?assets={$hash1}&assets={$hash2}&assets={$hash3}&storage={public} -H 'Authorization: Bearer tewr6867tre254123gerw...'`\

    Sample response: `6472310544002350978 5649110910991902369 6058080910136885651`\
    * The response is a list of the asset ids assigned to that hash
    * This request gets a transaction hash from the transaction receipt after writing into the blockchain (ex: ‘storage = public’)


# Verify API

