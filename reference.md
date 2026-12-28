# Reference
## Auth
<details><summary><code>client.auth.<a href="src/kard/auth/client.py">get_token</a>(...) -> TokenResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from kard import KardApi
from kard.environment import KardApiEnvironment

client = KardApi(
    client_id="<clientId>",
    client_secret="<clientSecret>",
    environment=KardApiEnvironment.PRODUCTION,
)

client.auth.get_token(
    client_id="client_id",
    client_secret="client_secret",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**client_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**client_secret:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**kard_target_issuer:** `typing.Optional[str]` — (Beta) Target issuer ID for partners managing multiple issuers on the Kard platform. When set, the auth token will be scoped to this specific issuer. Required if you manage more than one issuer; omit if you operate a single issuer integration.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Files
<details><summary><code>client.files.<a href="src/kard/files/client.py">get_metadata</a>(...) -> GetFilesMetadataResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves metadata for files associated with a specific issuer/organization.
This endpoint supports pagination and sorting options to efficiently navigate
through potentially large sets of file metadata.
<b>Required scopes:</b> `files.read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from kard import KardApi
from kard.environment import KardApiEnvironment

client = KardApi(
    client_id="<clientId>",
    client_secret="<clientSecret>",
    environment=KardApiEnvironment.PRODUCTION,
)

client.files.get_metadata(
    organization_id="organization-123",
    page_size=5,
    filter_date_from="2026-08-01T00:00:00Z",
    filter_date_to="2026-08-31T23:59:59Z",
    filter_file_type="payoutReconciliationFile",
    sort=[
        "-sentDate"
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organization_id:** `OrganizationId` 
    
</dd>
</dl>

<dl>
<dd>

**filter_date_from:** `typing.Optional[str]` — Start of the range, applied to the file's original send date (`sentAt`), which a regenerated file keeps (format ISO8601). If not provided, defaults to current date minus 1 month.
    
</dd>
</dl>

<dl>
<dd>

**filter_date_to:** `typing.Optional[str]` — End of the range, applied to the file's original send date (`sentAt`), which a regenerated file keeps (format ISO8601). If not provided, defaults to current date.
    
</dd>
</dl>

<dl>
<dd>

**filter_file_type:** `typing.Optional[FileType]` — File type to return. `payoutReconciliationFile` and its deprecated alias `monthlyReconciliationFile` return the same files; `type` on each record echoes the name used in the filter.
    
</dd>
</dl>

<dl>
<dd>

**page_size:** `typing.Optional[int]` — Number of items per page. Defaults to 10 if not specified and maximum value allowed 100 items per page.
    
</dd>
</dl>

<dl>
<dd>

**page_after:** `typing.Optional[str]` — Cursor for forward pagination (next page).
    
</dd>
</dl>

<dl>
<dd>

**page_before:** `typing.Optional[str]` — Cursor for backward pagination (previous page).
    
</dd>
</dl>

<dl>
<dd>

**sort:** `typing.Optional[typing.Union[FilesMetadataSortOptions, typing.Sequence[FilesMetadataSortOptions]]]` — If provided, response will be sorted by the specified fields. Defaults to descending sentDate, equivalent to "-sentDate"
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Organizations
<details><summary><code>client.organizations.<a href="src/kard/organizations/client.py">get</a>() -> ExternalOrganizationResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve organization details for the authenticated issuer
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from kard import KardApi
from kard.environment import KardApiEnvironment

client = KardApi(
    client_id="<clientId>",
    client_secret="<clientSecret>",
    environment=KardApiEnvironment.PRODUCTION,
)

client.organizations.get()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Ping
<details><summary><code>client.ping.<a href="src/kard/ping/client.py">ping</a>() -> PingResponseObject</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Call this endpoint to verify network connectivity and service availability.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from kard import KardApi
from kard.environment import KardApiEnvironment

client = KardApi(
    client_id="<clientId>",
    client_secret="<clientSecret>",
    environment=KardApiEnvironment.PRODUCTION,
)

client.ping.ping()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Transactions
<details><summary><code>client.transactions.<a href="src/kard/transactions/client.py">create</a>(...) -> TransactionsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Call this endpoint to send all transactions made by all your enrolled users in your rewards program. The request body will depend on the transaction type.<br/>
Please use the correct type when calling the endpoint:
- `transaction`: These incoming transactions will be processed and matched by the Kard system. Learn more about the [Transaction CLO Matching](https://github.com/kard-financial/kard-postman#c-transaction-clo-matching) flow here.
- `coreTransaction`: For transactions from core banking systems with limited card-level data.<br/>

<b>Required scopes:</b> `transaction:write`<br/>
<b>Note:</b> `Maximum of 500 transactions can be created per request`.<br/>
<b>Partial acceptance:</b> when ingestion is over capacity, the transactions that could not be queued come back as `429` items in a `207` response, and the rest of the batch is queued. Send only those again, with the same `id`, after the `Retry-After` header. If none of the batch could be queued, the whole response is a `429` that lists each transaction. See [Rate Limits](/2024-10-01/api/integration-guides/rate-limits#partially-accepted-batches).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from kard import KardApi
from kard.environment import KardApiEnvironment
from kard.transactions import Transactions_Transaction, TransactionsAttributes, Merchant, ProcessorMid_Visa, VisaMidDetails
import datetime

client = KardApi(
    client_id="<clientId>",
    client_secret="<clientSecret>",
    environment=KardApiEnvironment.PRODUCTION,
)

client.transactions.create(
    organization_id="organization-123",
    data=[
        Transactions_Transaction(
            id="309rjfoincor3icno3rind093cdow3jciwjdwcm",
            attributes=TransactionsAttributes(
                user_id="6FHt5b6Fnp0qdomMEy5AN6PXcSJIeX69",
                status="APPROVED",
                amount=1000,
                subtotal=800,
                currency="USD",
                direction="DEBIT",
                classification="PURCHASE",
                payment_type="CARD",
                description="ADVANCEAUTO",
                description_2="ADVANCEAUTO",
                mcc="1234",
                card_bin="123456",
                card_last_four="4321",
                authorization_date=datetime.datetime.fromisoformat("2021-07-02T17:47:06+00:00"),
                merchant=Merchant(
                    id="12345678901234567",
                    name="ADVANCEAUTO",
                    addr_street="125 Main St",
                    addr_city="Philadelphia",
                    addr_state="PA",
                    addr_zipcode="19147",
                    addr_country="United States",
                    latitude="37.9419429",
                    longitude="-73.1446869",
                    store_id="12345",
                ),
                authorization_code="123456",
                retrieval_reference_number="100804333919",
                acquirer_reference_number="1234567890123456789012345678",
                system_trace_audit_number="333828",
                transaction_id="2467de37-cbdc-416d-a359-75de87bfffb0",
                card_product_id="1234567890123456789012345678",
                processor_mids=ProcessorMid_Visa(
                    mids=VisaMidDetails(
                        vmid="12345678901",
                        vsid="12345678",
                    ),
                ),
            ),
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organization_id:** `OrganizationId` 
    
</dd>
</dl>

<dl>
<dd>

**data:** `typing.List[Transactions]` 

Discriminated union representing the request body for submitting a transaction.
Use `type` to distinguish between the two:
- `transaction`: For transactions requiring processing and matching by the Kard system.
- `coreTransaction`: For transactions from core banking systems with limited card-level data.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.transactions.<a href="src/kard/transactions/client.py">create_fraud_markers</a>(...) -> FraudulentTransactionObject</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Call this endpoint to flag a submitted transaction as fraudulent. This will prevent it from being rewarded.<br/>

<b>Required scopes:</b>&nbsp;&nbsp;`transaction:write`<br/>
<b>Note:</b> `Maximum of 500 fraudulent transactions can be created per request`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from kard import KardApi
from kard.environment import KardApiEnvironment
from kard.transactions import FraudulentTransactionData, FraudulentTransactionAttributes

client = KardApi(
    client_id="<clientId>",
    client_secret="<clientSecret>",
    environment=KardApiEnvironment.PRODUCTION,
)

client.transactions.create_fraud_markers(
    organization_id="organization-123",
    data=[
        FraudulentTransactionData(
            id="myTxnId12345",
            type="fraudulentTransaction",
            attributes=FraudulentTransactionAttributes(
                user_id="userId123",
            ),
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organization_id:** `OrganizationId` 
    
</dd>
</dl>

<dl>
<dd>

**data:** `typing.List[FraudulentTransactionData]` — List of fraudulent transactions to report
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.transactions.<a href="src/kard/transactions/client.py">create_audits</a>(...) -> CreateAuditResponseBody</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Call this endpoint to request that a particular transaction be audited further by the Kard system, in the event of a missing cashback claim, incorrect cashback amount claim or other mis-match claims.<br/>
<b>Required scopes:</b> `audit:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from kard import KardApi
from kard.environment import KardApiEnvironment
from kard.transactions import CreateAuditRequestDataUnion_Audit, AuditAttributes

client = KardApi(
    client_id="<clientId>",
    client_secret="<clientSecret>",
    environment=KardApiEnvironment.PRODUCTION,
)

client.transactions.create_audits(
    organization_id="organization-123",
    user_id="user-123",
    data=[
        CreateAuditRequestDataUnion_Audit(
            attributes=AuditAttributes(
                audit_code=8001,
                merchant_name="Caribbean Goodness",
                audit_description="duplicate transaction",
                transaction_id="issuerTransaction123",
            ),
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organization_id:** `OrganizationId` 
    
</dd>
</dl>

<dl>
<dd>

**user_id:** `str` — The ID of the user as defined on the issuers system
    
</dd>
</dl>

<dl>
<dd>

**data:** `typing.List[CreateAuditRequestDataUnion]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.transactions.<a href="src/kard/transactions/client.py">create_bulk_transactions_upload_url</a>(...) -> CreateFileUploadUrlResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Generates up to 10 presigned PUT URLs for uploading JSONL transaction files (up to 5GB each) directly
to storage. Each URL is valid for 15 minutes. Use the returned URL to upload the file via an HTTP PUT request with the
binary file content as the body. If a URL expires before the upload completes, you must request a new one.
Files can be uploaded as plain JSONL or as a gzip-compressed file.
Supports both `incomingTransactionsFile` for daily transaction ingestion and `historicalTransactionsFile` for historical transaction ingestion. See the [Historical Transaction Uploads](/2024-10-01/api/integration-guides/historical-transaction-uploads) integration guide for details on the historical flow.
<b>Required scopes:</b> `files:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from kard import KardApi
from kard.environment import KardApiEnvironment
from kard.transactions import CreateFileUploadData, CreateFileUploadAttributes

client = KardApi(
    client_id="<clientId>",
    client_secret="<clientSecret>",
    environment=KardApiEnvironment.PRODUCTION,
)

client.transactions.create_bulk_transactions_upload_url(
    organization_id="organization-123",
    data=[
        CreateFileUploadData(
            type="incomingTransactionsFile",
            attributes=CreateFileUploadAttributes(
                filename="transaction_12345.jsonl",
            ),
        ),
        CreateFileUploadData(
            type="incomingTransactionsFile",
            attributes=CreateFileUploadAttributes(
                filename="transaction_67890.jsonl",
            ),
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organization_id:** `OrganizationId` 
    
</dd>
</dl>

<dl>
<dd>

**data:** `typing.List[CreateFileUploadData]` — List of file upload requests (1–10 items per request).
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.transactions.<a href="src/kard/transactions/client.py">get_earned_rewards</a>(...) -> GetEarnedRewardsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve rewarded transaction history for a specific user. By default this returns only SETTLED transactions within the last 12 months regardless of payment status. Pass `filter[range]` to narrow the window to the last 6 months (`6M`), last 3 months (`3M`), or year to date (`YTD`). Pass `filter[paidInFullOnly]=true` to restrict the response to matched transactions that have been paid in full to the issuer (`paidToIssuer` is `PAID_IN_FULL`).
<br/>
<b>Required scopes:</b> `transaction:read`
<br/>
<b>Query Limit:</b> Maximum of 12 months of transaction data can be queried.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from kard import KardApi
from kard.environment import KardApiEnvironment

client = KardApi(
    client_id="<clientId>",
    client_secret="<clientSecret>",
    environment=KardApiEnvironment.PRODUCTION,
)

client.transactions.get_earned_rewards(
    organization_id="org-123",
    user_id="user-456",
    page_size=10,
    filter_status="APPROVED",
    include="merchant,offer.category",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organization_id:** `OrganizationId` 
    
</dd>
</dl>

<dl>
<dd>

**user_id:** `str` — The ID of the user as defined on the issuers system
    
</dd>
</dl>

<dl>
<dd>

**page_after:** `typing.Optional[str]` — Cursor for next page (base64-encoded timestamp + transaction ID)
    
</dd>
</dl>

<dl>
<dd>

**page_before:** `typing.Optional[str]` — Cursor for previous page (base64-encoded timestamp + transaction ID)
    
</dd>
</dl>

<dl>
<dd>

**page_size:** `typing.Optional[int]` — Number of results per page
    
</dd>
</dl>

<dl>
<dd>

**filter_status:** `typing.Optional[RewardedTransactionStatus]` — Filter by transaction status. Supported values are `APPROVED` and `SETTLED`. Defaults to `SETTLED` when omitted. When `APPROVED` is specified, only approved transactions that do not yet have a corresponding settled transaction are returned.
    
</dd>
</dl>

<dl>
<dd>

**filter_paid_in_full_only:** `typing.Optional[bool]` — When `true`, only return transactions that have been paid in full to the issuer (`paidToIssuer` is `PAID_IN_FULL`). By default (`false`), any matched transaction is returned regardless of payment status. This also controls whether unpaid transactions contribute to `lifetimeRewardsInCents`. Has no effect on `APPROVED` transactions, which are always returned when requested.
    
</dd>
</dl>

<dl>
<dd>

**filter_range:** `typing.Optional[EarnedRewardsRange]` — Time window for the returned transactions, ending now. Supported values are `12M`, `6M`, `3M`, and `YTD` (since January 1 of the current year). Defaults to `12M` when omitted. Also scopes `lifetimeRewardsInCents`, so the meta total always matches the returned rows.
    
</dd>
</dl>

<dl>
<dd>

**include:** `typing.Optional[str]` — Comma-separated list of related resources to include in the response. Supported values are `merchant`, `offer` and `offer.category`. `offer.category` is a relationship path: it includes each offer's category, and the offers themselves, which then link to their category under `relationships`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Users
<details><summary><code>client.users.<a href="src/kard/users/client.py">create</a>(...) -> CreateUsersObject</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Call this endpoint to enroll a specified user into your rewards program.<br/>

<b>Required scopes:</b>&nbsp;&nbsp;`user:write`<br/>
<b>Note:</b> `Maximum of 100 users can be created per request`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from kard import KardApi
from kard.environment import KardApiEnvironment
from kard.users import UserRequestDataUnion_User, UserRequestAttributes, PhoneNumber, PostalCode

client = KardApi(
    client_id="<clientId>",
    client_secret="<clientSecret>",
    environment=KardApiEnvironment.PRODUCTION,
)

client.users.create(
    organization_id="organization-123",
    data=[
        UserRequestDataUnion_User(
            id="1234567890",
            attributes=UserRequestAttributes(
                enrolled_rewards=[
                    "CARDLINKED"
                ],
                email="user@example.com",
                hashed_email="a94a8fe5ccb19ba61c4c0873d391e987982fbbd3e2d8a5b76e45a1d4c4e2e3a1",
                birth_year="1990",
                historical_transactions_sent=True,
                phone_numbers=[
                    PhoneNumber(
                        number="+14155552671",
                        type="MOBILE",
                    ),
                    PhoneNumber(
                        number="+12125550188",
                        type="HOME",
                    )
                ],
                postal_codes=[
                    PostalCode(
                        code="11238",
                        type="PHYSICAL",
                    ),
                    PostalCode(
                        code="10028",
                        type="BILLING",
                    )
                ],
                federated_user_id="9876543210",
            ),
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organization_id:** `OrganizationId` 
    
</dd>
</dl>

<dl>
<dd>

**request:** `CreateUsersObject` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.users.<a href="src/kard/users/client.py">get</a>(...) -> UserResponseObject</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Call this endpoint to fetch the details on a specified user.<br/>
<br/>
<b>Required scopes:</b>&nbsp;&nbsp;`user:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from kard import KardApi
from kard.environment import KardApiEnvironment

client = KardApi(
    client_id="<clientId>",
    client_secret="<clientSecret>",
    environment=KardApiEnvironment.PRODUCTION,
)

client.users.get(
    organization_id="organization-123",
    user_id="user-123",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organization_id:** `OrganizationId` 
    
</dd>
</dl>

<dl>
<dd>

**user_id:** `UserId` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.users.<a href="src/kard/users/client.py">update</a>(...) -> UserResponseObject</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Call this endpoint to update the details on a specified user.<br/>

<b>Required scopes:</b> `user:update`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from kard import KardApi
from kard.environment import KardApiEnvironment
from kard.users import UpdateUserRequestDataUnion_User, UpdateUserRequestAttributes, PhoneNumber, PostalCode

client = KardApi(
    client_id="<clientId>",
    client_secret="<clientSecret>",
    environment=KardApiEnvironment.PRODUCTION,
)

client.users.update(
    organization_id="organization-123",
    user_id="user-123",
    data=UpdateUserRequestDataUnion_User(
        id="1234567890",
        attributes=UpdateUserRequestAttributes(
            enrolled_rewards=[
                "CARDLINKED"
            ],
            email="user@example.com",
            hashed_email="a94a8fe5ccb19ba61c4c0873d391e987982fbbd3e2d8a5b76e45a1d4c4e2e3a1",
            birth_year="1990",
            phone_numbers=[
                PhoneNumber(
                    number="+14155552671",
                    type="MOBILE",
                ),
                PhoneNumber(
                    number="+12125550188",
                    type="HOME",
                )
            ],
            postal_codes=[
                PostalCode(
                    code="11238",
                    type="PHYSICAL",
                ),
                PostalCode(
                    code="10028",
                    type="BILLING",
                )
            ],
            federated_user_id="9876543210",
        ),
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organization_id:** `OrganizationId` 
    
</dd>
</dl>

<dl>
<dd>

**user_id:** `UserId` 
    
</dd>
</dl>

<dl>
<dd>

**data:** `UpdateUserRequestDataUnion` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.users.<a href="src/kard/users/client.py">delete</a>(...) -> DeleteUserResponseObject</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Call this endpoint to delete a specified enrolled user from the rewards program and Kard's system. Users can be re-enrolled into rewards by calling the [Create User](/2024-10-01/api/users/create) endpoint using the same `id` from before.<br/>

<b>Required scopes:</b> `user:delete`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from kard import KardApi
from kard.environment import KardApiEnvironment

client = KardApi(
    client_id="<clientId>",
    client_secret="<clientSecret>",
    environment=KardApiEnvironment.PRODUCTION,
)

client.users.delete(
    organization_id="organization-123",
    user_id="user-123",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organization_id:** `OrganizationId` 
    
</dd>
</dl>

<dl>
<dd>

**user_id:** `UserId` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Issuers Attributions
<details><summary><code>client.issuers.attributions.<a href="src/kard/issuers/attributions/client.py">list_attributions</a>(...) -> ListAttributionsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve the attribution events Kard stores for transaction matching, newest `eventDate` first.
These are the activations and impressions that count toward matching, plus every activate and boost
sent through the CTA endpoints. It is not a log of every impression, view or click.

`filter[startDate]` and `filter[endDate]` are required when `filter[userId]` is not provided, with a window of 31 days at most.

<b>Required scopes:</b> `rewards/attributions.read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from kard import KardApi
from kard.environment import KardApiEnvironment

client = KardApi(
    client_id="<clientId>",
    client_secret="<clientSecret>",
    environment=KardApiEnvironment.PRODUCTION,
)

client.issuers.attributions.list_attributions(
    organization_id="organization-123",
    filter_user_id="user-123",
    filter_type="offerAttribution",
    filter_entity_id="offer-456",
    filter_event_code=[
        "ACTIVATE"
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organization_id:** `OrganizationId` 
    
</dd>
</dl>

<dl>
<dd>

**filter_user_id:** `typing.Optional[UserId]` — Return events for this user only
    
</dd>
</dl>

<dl>
<dd>

**filter_type:** `typing.Optional[AttributionType]` — Return events of this attribution type only
    
</dd>
</dl>

<dl>
<dd>

**filter_entity_id:** `typing.Optional[str]` — The offer, notification or slot ID, depending on `filter[type]`. To look up an offer, use it with `filter[type]=offerAttribution`.
    
</dd>
</dl>

<dl>
<dd>

**filter_event_code:** `typing.Optional[typing.Union[EventCode, typing.Sequence[EventCode]]]` — Return events with any of these event codes
    
</dd>
</dl>

<dl>
<dd>

**filter_medium:** `typing.Optional[typing.Union[AttributionMedium, typing.Sequence[AttributionMedium]]]` — Return events with any of these mediums
    
</dd>
</dl>

<dl>
<dd>

**filter_rank:** `typing.Optional[int]` — Match `state.rank`, the offer's position in the list when the event happened. Only events recorded after this endpoint launched carry `state`.
    
</dd>
</dl>

<dl>
<dd>

**filter_placement_id:** `typing.Optional[str]` — Match `state.placementId`. Only events recorded after this endpoint launched carry `state`.
    
</dd>
</dl>

<dl>
<dd>

**filter_start_date:** `typing.Optional[datetime.datetime]` — Return events with `eventDate` at or after this time (ISO 8601, inclusive)
    
</dd>
</dl>

<dl>
<dd>

**filter_end_date:** `typing.Optional[datetime.datetime]` — Return events with `eventDate` before this time (ISO 8601, exclusive)
    
</dd>
</dl>

<dl>
<dd>

**page_after:** `typing.Optional[str]` — Cursor for forward pagination (next page), taken from `links.next`.
    
</dd>
</dl>

<dl>
<dd>

**page_before:** `typing.Optional[str]` — Cursor for backward pagination (previous page), taken from `links.prev`.
    
</dd>
</dl>

<dl>
<dd>

**page_size:** `typing.Optional[int]` — Number of items per page. Defaults to 10 if not specified and maximum value allowed 100 items per page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Notifications Subscriptions
<details><summary><code>client.notifications.subscriptions.<a href="src/kard/notifications/subscriptions/client.py">get</a>(...) -> SubscriptionsResponseObject</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Call this endpoint to fetch the subscriptions of the provided issuer.<br/>
<b>Required scopes:</b> `notifications:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from kard import KardApi
from kard.environment import KardApiEnvironment

client = KardApi(
    client_id="<clientId>",
    client_secret="<clientSecret>",
    environment=KardApiEnvironment.PRODUCTION,
)

client.notifications.subscriptions.get(
    organization_id="organization-123",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organization_id:** `OrganizationId` 
    
</dd>
</dl>

<dl>
<dd>

**filter_event_name:** `typing.Optional[NotificationType]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.notifications.subscriptions.<a href="src/kard/notifications/subscriptions/client.py">create</a>(...) -> CreateSubscriptionsResponseObject</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Call this endpoint to subscribe to notification events.<br/>
<b>Required scopes:</b> `notifications:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from kard import KardApi
from kard.environment import KardApiEnvironment
from kard.notifications.subscriptions import SubscriptionRequestUnion_Subscription, SubscriptionRequestAttributes

client = KardApi(
    client_id="<clientId>",
    client_secret="<clientSecret>",
    environment=KardApiEnvironment.PRODUCTION,
)

client.notifications.subscriptions.create(
    organization_id="organization-123",
    data=[
        SubscriptionRequestUnion_Subscription(
            attributes=SubscriptionRequestAttributes(
                event_name="earnedRewardApproved",
                webhook_url="https://webhookUrl.com/post",
                enabled=True,
            ),
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organization_id:** `OrganizationId` 
    
</dd>
</dl>

<dl>
<dd>

**data:** `typing.List[SubscriptionRequestUnion]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.notifications.subscriptions.<a href="src/kard/notifications/subscriptions/client.py">update</a>(...) -> UpdateSubscriptionsResponseObject</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Call this endpoint to update existing notification subscriptions.<br/>
<b>Required scopes:</b> `notifications:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from kard import KardApi
from kard.environment import KardApiEnvironment
from kard.notifications.subscriptions import UpdateSubscriptionRequestUnion_Subscription, UpdateSubscriptionRequestAttributes

client = KardApi(
    client_id="<clientId>",
    client_secret="<clientSecret>",
    environment=KardApiEnvironment.PRODUCTION,
)

client.notifications.subscriptions.update(
    organization_id="organization-123",
    subscription_id="subscription-123",
    data=UpdateSubscriptionRequestUnion_Subscription(
        attributes=UpdateSubscriptionRequestAttributes(
            event_name="earnedRewardApproved",
            webhook_url="https://webhookUrl.com/post",
            enabled=True,
        ),
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organization_id:** `OrganizationId` 
    
</dd>
</dl>

<dl>
<dd>

**subscription_id:** `SubscriptionId` 
    
</dd>
</dl>

<dl>
<dd>

**data:** `UpdateSubscriptionRequestUnion` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Organizations Children
<details><summary><code>client.organizations.children.<a href="src/kard/organizations/children/client.py">list</a>(...) -> ChildOrganizationListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List child organizations belonging to the authenticated issuer
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from kard import KardApi
from kard.environment import KardApiEnvironment

client = KardApi(
    client_id="<clientId>",
    client_secret="<clientSecret>",
    environment=KardApiEnvironment.PRODUCTION,
)

client.organizations.children.list(
    organization_id="organizationId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organization_id:** `str` — Unique identifier of the parent organization
    
</dd>
</dl>

<dl>
<dd>

**page_after:** `typing.Optional[str]` — Cursor value for the next page of results
    
</dd>
</dl>

<dl>
<dd>

**page_size:** `typing.Optional[int]` — Maximum number of records to return [1 - 200] (default = 200)
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organizations.children.<a href="src/kard/organizations/children/client.py">create</a>(...) -> ChildOrganizationResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a child organization by cloning the parent and overriding specified fields. An 8-digit numeric ID is generated automatically. The name is required, must contain at least two letters or numbers, and may contain only letters, numbers, and spaces.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from kard import KardApi
from kard.environment import KardApiEnvironment
from kard.organizations.children import CreateChildRequestData, CreateChildAttributes

client = KardApi(
    client_id="<clientId>",
    client_secret="<clientSecret>",
    environment=KardApiEnvironment.PRODUCTION,
)

client.organizations.children.create(
    organization_id="organizationId",
    data=CreateChildRequestData(
        type="organization",
        attributes=CreateChildAttributes(
            name="name",
        ),
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organization_id:** `str` — Unique identifier of the parent organization
    
</dd>
</dl>

<dl>
<dd>

**data:** `CreateChildRequestData` — Child organization data for creation
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organizations.children.<a href="src/kard/organizations/children/client.py">get</a>(...) -> ChildOrganizationResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a specific child organization
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from kard import KardApi
from kard.environment import KardApiEnvironment

client = KardApi(
    client_id="<clientId>",
    client_secret="<clientSecret>",
    environment=KardApiEnvironment.PRODUCTION,
)

client.organizations.children.get(
    organization_id="organizationId",
    child_id="childId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organization_id:** `str` — Unique identifier of the parent organization
    
</dd>
</dl>

<dl>
<dd>

**child_id:** `str` — Unique identifier of the child organization
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organizations.children.<a href="src/kard/organizations/children/client.py">delete</a>(...) -> DeleteResourceResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete a child organization
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from kard import KardApi
from kard.environment import KardApiEnvironment

client = KardApi(
    client_id="<clientId>",
    client_secret="<clientSecret>",
    environment=KardApiEnvironment.PRODUCTION,
)

client.organizations.children.delete(
    organization_id="organizationId",
    child_id="childId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organization_id:** `str` — Unique identifier of the parent organization
    
</dd>
</dl>

<dl>
<dd>

**child_id:** `str` — Unique identifier of the child organization
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organizations.children.<a href="src/kard/organizations/children/client.py">update</a>(...) -> ChildOrganizationResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update a child organization. Only the name can be changed.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from kard import KardApi
from kard.environment import KardApiEnvironment
from kard.organizations.children import UpdateChildRequestData, UpdateChildAttributes

client = KardApi(
    client_id="<clientId>",
    client_secret="<clientSecret>",
    environment=KardApiEnvironment.PRODUCTION,
)

client.organizations.children.update(
    organization_id="organizationId",
    child_id="childId",
    data=UpdateChildRequestData(
        type="organization",
        attributes=UpdateChildAttributes(),
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organization_id:** `str` — Unique identifier of the parent organization
    
</dd>
</dl>

<dl>
<dd>

**child_id:** `str` — Unique identifier of the child organization
    
</dd>
</dl>

<dl>
<dd>

**data:** `UpdateChildRequestData` — Child organization data for update
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Organizations ContentStrategies
<details><summary><code>client.organizations.content_strategies.<a href="src/kard/organizations/content_strategies/client.py">list</a>(...) -> ContentStrategyListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List content strategies belonging to the authenticated organization
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from kard import KardApi
from kard.environment import KardApiEnvironment

client = KardApi(
    client_id="<clientId>",
    client_secret="<clientSecret>",
    environment=KardApiEnvironment.PRODUCTION,
)

client.organizations.content_strategies.list(
    organization_id="organizationId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organization_id:** `str` — Unique identifier of the organization
    
</dd>
</dl>

<dl>
<dd>

**filter_name:** `typing.Optional[str]` — Filter by exact content strategy name (unique within an organization)
    
</dd>
</dl>

<dl>
<dd>

**page_after:** `typing.Optional[str]` — Cursor value for the next page of results
    
</dd>
</dl>

<dl>
<dd>

**page_size:** `typing.Optional[int]` — Maximum number of records to return [1 - 200] (default = 200)
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organizations.content_strategies.<a href="src/kard/organizations/content_strategies/client.py">create</a>(...) -> ContentStrategyResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a content strategy for the organization. The strategy name must be unique within the organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from kard import KardApi
from kard.environment import KardApiEnvironment
from kard.organizations.content_strategies import CreateContentStrategyRequestData, CreateContentStrategyAttributes, ContentStrategyFilters

client = KardApi(
    client_id="<clientId>",
    client_secret="<clientSecret>",
    environment=KardApiEnvironment.PRODUCTION,
)

client.organizations.content_strategies.create(
    organization_id="org-123",
    data=CreateContentStrategyRequestData(
        type="contentStrategy",
        attributes=CreateContentStrategyAttributes(
            name="Featured Travel",
            sort="HIGHEST_CASHBACK",
            filters=ContentStrategyFilters(
                merchants=[
                    "merchant-123"
                ],
                offer_features=[
                    "INTERACTIVE"
                ],
            ),
            categories=[
                "Travel"
            ],
            category_exclusions=[
                "Gas"
            ],
            merchant_exclusions=[
                "merchant-abc"
            ],
        ),
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organization_id:** `str` — Unique identifier of the organization
    
</dd>
</dl>

<dl>
<dd>

**data:** `CreateContentStrategyRequestData` — Content strategy data for creation
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organizations.content_strategies.<a href="src/kard/organizations/content_strategies/client.py">get</a>(...) -> ContentStrategyResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a specific content strategy
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from kard import KardApi
from kard.environment import KardApiEnvironment

client = KardApi(
    client_id="<clientId>",
    client_secret="<clientSecret>",
    environment=KardApiEnvironment.PRODUCTION,
)

client.organizations.content_strategies.get(
    organization_id="organizationId",
    content_strategy_id="contentStrategyId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organization_id:** `str` — Unique identifier of the organization
    
</dd>
</dl>

<dl>
<dd>

**content_strategy_id:** `str` — Unique identifier of the content strategy (UUID v7)
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organizations.content_strategies.<a href="src/kard/organizations/content_strategies/client.py">update</a>(...) -> ContentStrategyResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Replace a content strategy. All fields must be provided; any omitted attribute is treated as cleared.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from kard import KardApi
from kard.environment import KardApiEnvironment
from kard.organizations.content_strategies import UpdateContentStrategyRequestData, UpdateContentStrategyAttributes, ContentStrategyFilters

client = KardApi(
    client_id="<clientId>",
    client_secret="<clientSecret>",
    environment=KardApiEnvironment.PRODUCTION,
)

client.organizations.content_strategies.update(
    organization_id="organizationId",
    content_strategy_id="contentStrategyId",
    data=UpdateContentStrategyRequestData(
        type="contentStrategy",
        attributes=UpdateContentStrategyAttributes(
            name="name",
            filters=ContentStrategyFilters(),
            categories=[
                "Arts & Entertainment"
            ],
            category_exclusions=[
                "Arts & Entertainment"
            ],
            merchant_exclusions=[
                "merchantExclusions"
            ],
        ),
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organization_id:** `str` — Unique identifier of the organization
    
</dd>
</dl>

<dl>
<dd>

**content_strategy_id:** `str` — Unique identifier of the content strategy (UUID v7)
    
</dd>
</dl>

<dl>
<dd>

**data:** `UpdateContentStrategyRequestData` — Content strategy data for update
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organizations.content_strategies.<a href="src/kard/organizations/content_strategies/client.py">delete</a>(...) -> DeleteResourceResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete a content strategy. Returns 409 if the strategy is still referenced by another resource.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from kard import KardApi
from kard.environment import KardApiEnvironment

client = KardApi(
    client_id="<clientId>",
    client_secret="<clientSecret>",
    environment=KardApiEnvironment.PRODUCTION,
)

client.organizations.content_strategies.delete(
    organization_id="organizationId",
    content_strategy_id="contentStrategyId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organization_id:** `str` — Unique identifier of the organization
    
</dd>
</dl>

<dl>
<dd>

**content_strategy_id:** `str` — Unique identifier of the content strategy (UUID v7)
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Organizations Placements
<details><summary><code>client.organizations.placements.<a href="src/kard/organizations/placements/client.py">list</a>(...) -> PlacementListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List placements belonging to the authenticated organization
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from kard import KardApi
from kard.environment import KardApiEnvironment

client = KardApi(
    client_id="<clientId>",
    client_secret="<clientSecret>",
    environment=KardApiEnvironment.PRODUCTION,
)

client.organizations.placements.list(
    organization_id="organizationId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organization_id:** `str` — Unique identifier of the organization
    
</dd>
</dl>

<dl>
<dd>

**filter_type:** `typing.Optional[PlacementTypeFilter]` — Filter by placement type (placement, placementPushNotification, placementEmail, placementBatchActivation, or placementGroup)
    
</dd>
</dl>

<dl>
<dd>

**filter_name:** `typing.Optional[str]` — Filter by exact placement name (unique within an organization per type)
    
</dd>
</dl>

<dl>
<dd>

**filter_content_strategy_id:** `typing.Optional[str]` — Filter by the ID of the content strategy linked to the placement
    
</dd>
</dl>

<dl>
<dd>

**include:** `typing.Optional[str]` — CSV list of related resources to embed in the `included` array. Supported paths: `contentStrategy` (the direct content strategy of a non-batch placement), `slots` (the slot resources of a batch-activation or group placement), `slots.placement` (and the placement each slot references), and `slots.placement.contentStrategy` (and the content strategy of each referenced placement). Dotted paths implicitly include all intermediate resources.
    
</dd>
</dl>

<dl>
<dd>

**page_after:** `typing.Optional[str]` — Cursor value for the next page of results
    
</dd>
</dl>

<dl>
<dd>

**page_size:** `typing.Optional[int]` — Maximum number of records to return [1 - 200] (default = 200)
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organizations.placements.<a href="src/kard/organizations/placements/client.py">create</a>(...) -> PlacementFormatUnion</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a placement for the organization. Use type "placement" for standard placements (requires name and availableSlots), "placementPushNotification" for push-notification placements (requires name and cadence; availableSlots is automatically set to 1), "placementEmail" for email placements (requires name, cadence, and availableSlots), "placementBatchActivation" for batch-activation placements (requires name, refreshInterval, and slots), or "placementGroup" for group placements (requires name and slots).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from kard import KardApi
from kard.environment import KardApiEnvironment
from kard.organizations.placements import CreatePlacementDataUnion_Placement, CreateStandardAttributes

client = KardApi(
    client_id="<clientId>",
    client_secret="<clientSecret>",
    environment=KardApiEnvironment.PRODUCTION,
)

client.organizations.placements.create(
    organization_id="org-123",
    data=CreatePlacementDataUnion_Placement(
        attributes=CreateStandardAttributes(
            name="Homepage Banner",
            available_slots=5,
        ),
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organization_id:** `str` — Unique identifier of the organization
    
</dd>
</dl>

<dl>
<dd>

**data:** `CreatePlacementDataUnion` — Placement data for creation
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organizations.placements.<a href="src/kard/organizations/placements/client.py">get</a>(...) -> PlacementResource</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a specific placement
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from kard import KardApi
from kard.environment import KardApiEnvironment

client = KardApi(
    client_id="<clientId>",
    client_secret="<clientSecret>",
    environment=KardApiEnvironment.PRODUCTION,
)

client.organizations.placements.get(
    organization_id="organizationId",
    placement_id="placementId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organization_id:** `str` — Unique identifier of the organization
    
</dd>
</dl>

<dl>
<dd>

**placement_id:** `str` — Unique identifier of the placement (UUID v7)
    
</dd>
</dl>

<dl>
<dd>

**include:** `typing.Optional[str]` — CSV list of related resources to embed in the `included` array. Supported paths: `contentStrategy` (the direct content strategy of a non-batch placement), `slots` (the slot resources of a batch-activation or group placement), `slots.placement` (and the placement each slot references), and `slots.placement.contentStrategy` (and the content strategy of each referenced placement). Dotted paths implicitly include all intermediate resources.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organizations.placements.<a href="src/kard/organizations/placements/client.py">update</a>(...) -> PlacementFormatUnion</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Replace a placement. All fields must be provided. Use type "placement", "placementPushNotification", "placementEmail", "placementBatchActivation", or "placementGroup" to set the placement kind. If the type is "placementPushNotification", availableSlots is automatically set to 1.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from kard import KardApi
from kard.environment import KardApiEnvironment
from kard.organizations.placements import UpdatePlacementDataUnion_Placement, UpdateStandardAttributes

client = KardApi(
    client_id="<clientId>",
    client_secret="<clientSecret>",
    environment=KardApiEnvironment.PRODUCTION,
)

client.organizations.placements.update(
    organization_id="organizationId",
    placement_id="placementId",
    data=UpdatePlacementDataUnion_Placement(
        attributes=UpdateStandardAttributes(
            name="name",
            available_slots=1,
        ),
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organization_id:** `str` — Unique identifier of the organization
    
</dd>
</dl>

<dl>
<dd>

**placement_id:** `str` — Unique identifier of the placement (UUID v7)
    
</dd>
</dl>

<dl>
<dd>

**data:** `UpdatePlacementDataUnion` — Placement data for update
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organizations.placements.<a href="src/kard/organizations/placements/client.py">delete</a>(...) -> DeleteResourceResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete a placement
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from kard import KardApi
from kard.environment import KardApiEnvironment

client = KardApi(
    client_id="<clientId>",
    client_secret="<clientSecret>",
    environment=KardApiEnvironment.PRODUCTION,
)

client.organizations.placements.delete(
    organization_id="organizationId",
    placement_id="placementId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organization_id:** `str` — Unique identifier of the organization
    
</dd>
</dl>

<dl>
<dd>

**placement_id:** `str` — Unique identifier of the placement (UUID v7)
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organizations.placements.<a href="src/kard/organizations/placements/client.py">create_on_demand</a>(...) -> OnDemandPlacementResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Fire a one-off ad-hoc push or email notification batch for the organization without a persistent placement. Pin the audience with exactly one of `placementId` or `offerIds` (supplying both or neither is rejected). Rate limited to once per 24 hours per issuer: a request inside the window returns 429 with a `Retry-After` header indicating how many seconds to wait. On success the workflow is triggered and a 202 is returned with the recorded request id.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from kard import KardApi
from kard.environment import KardApiEnvironment
from kard.organizations.placements_common import CreateOnDemandPlacementData, CreateOnDemandPlacementAttributes

client = KardApi(
    client_id="<clientId>",
    client_secret="<clientSecret>",
    environment=KardApiEnvironment.PRODUCTION,
)

client.organizations.placements.create_on_demand(
    organization_id="org-123",
    data=CreateOnDemandPlacementData(
        type="placementOnDemand",
        attributes=CreateOnDemandPlacementAttributes(
            medium="push",
            placement_id="01961e5a-b74c-7d42-8456-d3a1f2c90e71",
        ),
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organization_id:** `str` — Unique identifier of the organization
    
</dd>
</dl>

<dl>
<dd>

**data:** `CreateOnDemandPlacementData` — On-demand placement fire parameters
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Users Attributions
<details><summary><code>client.users.attributions.<a href="src/kard/users/attributions/client.py">create</a>(...) -> CreateAttributionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Call this endpoint to send attribution events made by a single enrolled user for processing. A maximum of 100 events can be included in a single request.

<b>Required scopes:</b> `attributions:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from kard import KardApi
from kard.environment import KardApiEnvironment
from kard.users.attributions import CreateAttributionRequestUnion_OfferAttribution, OfferAttributionAttributes, AttributionState, CreateAttributionRequestUnion_NotificationAttribution, NotificationAttributionAttributes
import datetime

client = KardApi(
    client_id="<clientId>",
    client_secret="<clientSecret>",
    environment=KardApiEnvironment.PRODUCTION,
)

client.users.attributions.create(
    organization_id="organization-123",
    user_id="user-123",
    data=[
        CreateAttributionRequestUnion_OfferAttribution(
            attributes=OfferAttributionAttributes(
                entity_id="60e4ba1da31c5a22a144c075",
                event_code="VIEW",
                medium="SEARCH",
                event_date=datetime.datetime.fromisoformat("2025-01-01T00:00:00+00:00"),
            ),
        ),
        CreateAttributionRequestUnion_OfferAttribution(
            attributes=OfferAttributionAttributes(
                entity_id="60e4ba1da31c5a22a144c077",
                event_code="IMPRESSION",
                medium="EMAIL",
                event_date=datetime.datetime.fromisoformat("2025-01-01T00:00:00+00:00"),
            ),
        ),
        CreateAttributionRequestUnion_OfferAttribution(
            attributes=OfferAttributionAttributes(
                entity_id="60e4ba1da31c5a22a144c078",
                event_code="IMPRESSION",
                medium="PRE_LOGIN",
                event_date=datetime.datetime.fromisoformat("2025-01-01T00:00:00+00:00"),
                state=AttributionState(
                    source="rewards-landing-page",
                    channel="mobile-app",
                ),
            ),
        ),
        CreateAttributionRequestUnion_NotificationAttribution(
            attributes=NotificationAttributionAttributes(
                entity_id="60e4ba1da31c5a22a144c076",
                event_code="IMPRESSION",
                medium="PUSH",
                event_date=datetime.datetime.fromisoformat("2025-01-01T00:00:00+00:00"),
            ),
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organization_id:** `OrganizationId` 
    
</dd>
</dl>

<dl>
<dd>

**user_id:** `UserId` 
    
</dd>
</dl>

<dl>
<dd>

**data:** `typing.List[CreateAttributionRequestUnion]` 

Discriminated union representing the request body for submitting attribution events.
Use `type` to distinguish between the two:
- `offerAttribution`: Events related to viewing or interacting with an offer.
- `notificationAttribution`: Events related to viewing or interacting with a notification.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.users.attributions.<a href="src/kard/users/attributions/client.py">activate</a>(...) -> ActivateOfferResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Record when a user activates an offer. Creates an attribution event with eventCode=ACTIVATE and medium=CTA.
Optionally include the offer data by passing `include=offer`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from kard import KardApi
from kard.environment import KardApiEnvironment

client = KardApi(
    client_id="<clientId>",
    client_secret="<clientSecret>",
    environment=KardApiEnvironment.PRODUCTION,
)

client.users.attributions.activate(
    organization_id="organization-123",
    user_id="user-123",
    offer_id="offer-456",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organization_id:** `OrganizationId` 
    
</dd>
</dl>

<dl>
<dd>

**user_id:** `UserId` 
    
</dd>
</dl>

<dl>
<dd>

**offer_id:** `str` — The unique identifier of the offer being activated
    
</dd>
</dl>

<dl>
<dd>

**supported_components:** `typing.Optional[typing.Union[ComponentType, typing.Sequence[ComponentType]]]` — UI component types to include in the offer response (when include=offer).
    
</dd>
</dl>

<dl>
<dd>

**include:** `typing.Optional[typing.Union[ActivateOfferIncludeOption, typing.Sequence[ActivateOfferIncludeOption]]]` — Related resources to include in the response. Allowed value is `offer`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.users.attributions.<a href="src/kard/users/attributions/client.py">boost</a>(...) -> BoostOfferResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Record when a user boosts an offer. Creates an attribution event with eventCode=BOOST and medium=CTA.
Optionally include the offer data by passing `include=offer`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from kard import KardApi
from kard.environment import KardApiEnvironment

client = KardApi(
    client_id="<clientId>",
    client_secret="<clientSecret>",
    environment=KardApiEnvironment.PRODUCTION,
)

client.users.attributions.boost(
    organization_id="organization-123",
    user_id="user-123",
    offer_id="offer-456",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organization_id:** `OrganizationId` 
    
</dd>
</dl>

<dl>
<dd>

**user_id:** `UserId` 
    
</dd>
</dl>

<dl>
<dd>

**offer_id:** `str` — The unique identifier of the offer being boosted
    
</dd>
</dl>

<dl>
<dd>

**supported_components:** `typing.Optional[typing.Union[ComponentType, typing.Sequence[ComponentType]]]` — UI component types to include in the offer response (when include=offer).
    
</dd>
</dl>

<dl>
<dd>

**include:** `typing.Optional[typing.Union[BoostOfferIncludeOption, typing.Sequence[BoostOfferIncludeOption]]]` — Related resources to include in the response. Allowed value is `offer`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.users.attributions.<a href="src/kard/users/attributions/client.py">activate_placement_slot</a>(...) -> ActivatePlacementSlotResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Record when a user activates a batch-activation placement slot. Writes a slot-level
`placementSlotAttribution` ACTIVATE event and fans out a per-offer
`offerAttribution` ACTIVATE event for every offer resolved by the slot's content
strategy. The slot-level event id and the resolved `offerIds` are returned so the
partner can render the batch immediately without an extra round-trip to re-fetch
the placement content.

<b>Required scopes:</b> `attributions:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from kard import KardApi
from kard.environment import KardApiEnvironment

client = KardApi(
    client_id="<clientId>",
    client_secret="<clientSecret>",
    environment=KardApiEnvironment.PRODUCTION,
)

client.users.attributions.activate_placement_slot(
    organization_id="organization-123",
    user_id="user-123",
    placement_id="018f8d6b-1abc-7def-9012-345678901234",
    slot_id="slot-a",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organization_id:** `OrganizationId` 
    
</dd>
</dl>

<dl>
<dd>

**user_id:** `UserId` 
    
</dd>
</dl>

<dl>
<dd>

**placement_id:** `str` — Unique identifier of the placement (UUID v7)
    
</dd>
</dl>

<dl>
<dd>

**slot_id:** `str` — Stable identifier for the slot within the placement
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Users Auth
<details><summary><code>client.users.auth.<a href="src/kard/users/auth/client.py">get_web_view_token</a>(...) -> WebViewTokenResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves an OAuth token for webview authentication.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from kard import KardApi
from kard.environment import KardApiEnvironment

client = KardApi(
    client_id="<clientId>",
    client_secret="<clientSecret>",
    environment=KardApiEnvironment.PRODUCTION,
)

client.users.auth.get_web_view_token(
    organization_id="organization-123",
    user_id="user-123",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organization_id:** `OrganizationId` 
    
</dd>
</dl>

<dl>
<dd>

**user_id:** `UserId` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Users Rewards
<details><summary><code>client.users.rewards.<a href="src/kard/users/rewards/client.py">offers</a>(...) -> OffersResponseObject</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve national brand offers that a specified user is eligible for. Call this endpoint to build out your
[targeted offers UX experience](/2024-10-01/api/getting-started#b-discover-a-lapsed-customer-clo). Local offers details
can be found by calling the [Get Eligible Locations](/2024-10-01/api/rewards/locations).<br/>
<b>Required scopes:</b> `rewards:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from kard import KardApi
from kard.environment import KardApiEnvironment

client = KardApi(
    client_id="<clientId>",
    client_secret="<clientSecret>",
    environment=KardApiEnvironment.PRODUCTION,
)

client.users.rewards.offers(
    organization_id="organization-123",
    user_id="user-123",
    page_size=1,
    filter_is_targeted=True,
    sort=[
        "-startDate"
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organization_id:** `OrganizationId` 
    
</dd>
</dl>

<dl>
<dd>

**user_id:** `UserId` 
    
</dd>
</dl>

<dl>
<dd>

**page_size:** `typing.Optional[int]` 
    
</dd>
</dl>

<dl>
<dd>

**page_after:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**page_before:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**filter_search:** `typing.Optional[str]` — Case-insensitive substring search. Returns offers whose offer name or category name contains the search string.
    
</dd>
</dl>

<dl>
<dd>

**filter_purchase_channel:** `typing.Optional[typing.Union[PurchaseChannel, typing.Sequence[PurchaseChannel]]]` 
    
</dd>
</dl>

<dl>
<dd>

**filter_category:** `typing.Optional[CategoryOption]` 
    
</dd>
</dl>

<dl>
<dd>

**filter_is_targeted:** `typing.Optional[bool]` 
    
</dd>
</dl>

<dl>
<dd>

**filter_has_interacted:** `typing.Optional[bool]` 

Deprecated: use `filter[canRedeem]`, which also returns offers that do not require attribution and gives display-always offers no priority. This filter keeps working.
When `true`, returns only offers the user has interacted with. First come offers that require an `ACTIVATE` attribution event and that the user has activated. Then come offers that require attribution with only an `IMPRESSION` event: viewing them through this endpoint logs that impression, so they need no prior event. When `false` or omitted, no interaction filter applies.
    
</dd>
</dl>

<dl>
<dd>

**filter_can_redeem:** `typing.Optional[bool]` — When `true`, returns the kinds of offers `filter[hasInteracted]=true` returns, plus offers that do not require attribution, including offers that only use optional events such as `BOOST`. Offers that require an `ACTIVATE` event the user has activated come first. Unlike `filter[hasInteracted]`, display-always offers get no priority, so one can be left out when another offer takes its merchant channel slot. When both filters are `true`, `filter[hasInteracted]` applies. When `false` or omitted, no redeemability filter applies.
    
</dd>
</dl>

<dl>
<dd>

**sort:** `typing.Optional[typing.Union[OfferSortOptions, typing.Sequence[OfferSortOptions]]]` — If provided, response will be sorted by the specified fields
    
</dd>
</dl>

<dl>
<dd>

**include:** `typing.Optional[typing.Union[str, typing.Sequence[str]]]` — CSV list of included resources in the response (e.g "categories"). Allowed value is `categories`.
    
</dd>
</dl>

<dl>
<dd>

**supported_components:** `typing.Optional[typing.Union[ComponentType, typing.Sequence[ComponentType]]]` — UI component types to include in the response.
    
</dd>
</dl>

<dl>
<dd>

**include_web_view_links:** `typing.Optional[bool]` — When `true`, each `standardOffer` resource carries a `links.details` URL that opens that offer's details page in the Kard WebView, already authenticated for the user. Append `&source=EMAIL` (or another channel) to attribute the visit. The URL embeds a long-lived user token, so treat it as a credential: place it only in messages sent to that user.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.users.rewards.<a href="src/kard/users/rewards/client.py">placement_content</a>(...) -> PlacementContentResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve the content for a placement. The placement type is resolved
server-side so callers no longer pick an endpoint by placement type.
Returns a JSON:API document whose `data` resources are self-describing
by `type`: a standard placement returns `standardOffer` resources (with
`links`, optional `included` categories, and `meta`); a batch-activation
or group placement returns `placementBatch` slot resources. Distinguish
the two by each resource's `type`. Email and push-notification
placements also return `standardOffer` resources, as a preview of a
send: up to `availableSlots` offers for email and up to one offer for push.<br/>
<b>Required scopes:</b> `rewards:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from kard import KardApi
from kard.environment import KardApiEnvironment

client = KardApi(
    client_id="<clientId>",
    client_secret="<clientSecret>",
    environment=KardApiEnvironment.PRODUCTION,
)

client.users.rewards.placement_content(
    organization_id="organization-123",
    user_id="user-123",
    placement_id="placement-homepage-banner",
    include=[
        "categories"
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organization_id:** `OrganizationId` 
    
</dd>
</dl>

<dl>
<dd>

**user_id:** `UserId` 
    
</dd>
</dl>

<dl>
<dd>

**placement_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**include:** `typing.Optional[typing.Union[str, typing.Sequence[str]]]` — CSV list of included resources in the response (e.g "categories"). Allowed value is `categories`. Only applies to standard placements (those returning `standardOffer` resources).
    
</dd>
</dl>

<dl>
<dd>

**supported_components:** `typing.Optional[typing.Union[ComponentType, typing.Sequence[ComponentType]]]` — UI component types to include in the response.
    
</dd>
</dl>

<dl>
<dd>

**include_web_view_links:** `typing.Optional[bool]` — When `true`, each `standardOffer` resource carries a `links.details` URL that opens that offer's details page in the Kard WebView, already authenticated for the user. This covers offers in `data` for standard, email, and push placements, and offers inside each `placementBatch` slot. Append `&source=EMAIL` (or another channel) to attribute the visit. The URL embeds a long-lived user token, so treat it as a credential: place it only in messages sent to that user.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.users.rewards.<a href="src/kard/users/rewards/client.py">locations</a>(...) -> LocationsResponseObject</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve national and local geographic locations that a specified user has eligible in-store offers at. Use this endpoint to build
out your [map-specific UX experiences](/2024-10-01/api/getting-started#c-discover-clos-near-you-map-view).<br/>
<br/>
<b>Required scopes:</b> `rewards:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from kard import KardApi
from kard.environment import KardApiEnvironment

client = KardApi(
    client_id="<clientId>",
    client_secret="<clientSecret>",
    environment=KardApiEnvironment.PRODUCTION,
)

client.users.rewards.locations(
    organization_id="organization-123",
    user_id="user-123",
    page_size=1,
    filter_latitude=39.9419429,
    filter_longitude=-75.1446869,
    filter_radius=10,
    include=[
        "offers,categories"
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organization_id:** `OrganizationId` 
    
</dd>
</dl>

<dl>
<dd>

**user_id:** `UserId` 
    
</dd>
</dl>

<dl>
<dd>

**page_size:** `typing.Optional[int]` 
    
</dd>
</dl>

<dl>
<dd>

**page_after:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**page_before:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**filter_name:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**filter_city:** `typing.Optional[str]` — Case-insensitive substring match on the location's city. Never defines the search area; applied as an additional constraint alongside a radius search when `filter[latitude]`/`filter[longitude]`/`filter[radius]` are also provided.
    
</dd>
</dl>

<dl>
<dd>

**filter_zip_code:** `typing.Optional[str]` — Exact-match filter on the location's zip code. Never defines the search area; applied as an additional constraint alongside a radius search when `filter[latitude]`/`filter[longitude]`/`filter[radius]` are also provided.
    
</dd>
</dl>

<dl>
<dd>

**filter_state:** `typing.Optional[State]` — Exact-match filter on the location's state. Never defines the search area; applied as an additional constraint alongside a radius search when `filter[latitude]`/`filter[longitude]`/`filter[radius]` are also provided.
    
</dd>
</dl>

<dl>
<dd>

**filter_category:** `typing.Optional[CategoryOption]` 
    
</dd>
</dl>

<dl>
<dd>

**filter_longitude:** `typing.Optional[float]` — Longitude of the point to search around. Must be provided together with `filter[latitude]`; combine with `filter[radius]` to run a radius search.
    
</dd>
</dl>

<dl>
<dd>

**filter_latitude:** `typing.Optional[float]` — Latitude of the point to search around. Must be provided together with `filter[longitude]`; combine with `filter[radius]` to run a radius search.
    
</dd>
</dl>

<dl>
<dd>

**filter_radius:** `typing.Optional[int]` — Radius in miles to search around the point given by `filter[latitude]`/`filter[longitude]` (default 10, minimum 1). Has no effect unless both latitude and longitude are also provided — it is ignored when only `filter[zipCode]`, `filter[city]`, or `filter[state]` is used, without lat/long.
    
</dd>
</dl>

<dl>
<dd>

**sort:** `typing.Optional[typing.Union[LocationSortOptions, typing.Sequence[LocationSortOptions]]]` — If provided, response will be sorted by the specified fields. Defaults to newest first, equivalent to descending `createdDate`; when `filter[latitude]`/`filter[longitude]` are provided, locations are ordered by ascending distance from that point first, then newest first.
    
</dd>
</dl>

<dl>
<dd>

**include:** `typing.Optional[typing.Union[str, typing.Sequence[str]]]` — CSV list of included resources in the response (e.g "offers,categories"). Allowed values are `offers` and `categories`.
    
</dd>
</dl>

<dl>
<dd>

**supported_components:** `typing.Optional[typing.Union[ComponentType, typing.Sequence[ComponentType]]]` — UI component types to include in included offers.
    
</dd>
</dl>

<dl>
<dd>

**include_web_view_links:** `typing.Optional[bool]` — When `true`, each included `standardOffer` resource carries a `links.details` URL that opens that offer's details page in the Kard WebView, already authenticated for the user. Requires `include=offers`. Append `&source=EMAIL` (or another channel) to attribute the visit. The URL embeds a long-lived user token, so treat it as a credential: place it only in messages sent to that user.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

