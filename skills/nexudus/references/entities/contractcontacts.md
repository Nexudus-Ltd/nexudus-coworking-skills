# ContractContacts

<!-- BEGIN:GENERATED entity=ContractContacts -->

A contract contact (internally ContractContact) is a person or name registered on a customer's contract: a virtual office contract, or one whose plan requests identity or AML checks. Directors (ContractContactType Director) are the company's directors or beneficial owners and the people identity, address and AML checks run on; company aliases (CompanyAlias) are other company or trading names the customer receives mail under; nominated recipients (NominatedRecipient) are people authorised to receive the company's mail, each with forwarding addresses; the screened company (ScreenedCompany) is the customer's own company, screened against sanctions lists on plans that request AML checks. Staff use these records to match incoming mail and deliveries to the right contract. Every contact belongs to one contract: filter with coworkerContract_id and contractContactType to list one kind of contact on a contract.

ContractContacts support Search, Get, Create, Update, Delete.

| Command | Description |
| --- | --- |
| `nexudus contractcontacts list --agent` | List all contractcontacts |
| `nexudus contractcontacts list --id <id> --agent` | Filter by single ID |
| `nexudus contractcontacts list --id <id1> --id <id2> --agent` | Filter by multiple IDs |
| `nexudus contractcontacts list --unique-id <guid> --agent` | Filter by UniqueId (GUID) |
| `nexudus contractcontacts list --coworker-full-name <value> --email <value> --agent` | Filter contractcontacts by properties |
| `nexudus contractcontacts list --page-number 2 --page-size 10 --agent` | Paginated list |
| `nexudus contractcontacts list --order-by <property> --dir 0 --agent` | Sort results (0=asc, 1=desc) |
| `nexudus contractcontacts get <id> --agent` | Get single contractcontact |
| `nexudus contractcontacts create --coworker-contract-id <value> --full-name <value> --contract-contact-type <value> --agent` | Create contractcontact |
| `nexudus contractcontacts update <id> --name "New Name" --agent` | Update contractcontact |
| `nexudus contractcontacts delete <id> --yes --agent` | Delete contractcontact (no prompt) |

#### ContractContact list filter options

| Option | Type | Description |
| --- | --- | --- |
| `--coworker-contract-id` | long | ID of the customer contract this contact is registered on. Contacts are used on virtual office contracts and on contracts whose plan requests identity or AML checks, and the contract decides the contact's location and the customer who holds it. Set it when creating the contact; to register the same person on another contract, create a new contact there. |
| `--coworker-contract-quantity` | int | Display value for CoworkerContract.Quantity. |
| `--from-coworker-contract-quantity` | range | |
| `--to-coworker-contract-quantity` | range | |
| `--coworker-contract-floor-plan-desk-ids` | string | Display value for CoworkerContract.FloorPlanDeskIds. |
| `--coworker-contract-floor-plan-desk-names` | string | Display value for CoworkerContract.FloorPlanDeskNames. |
| `--coworker-contract-tariff-name` | string | Display value for CoworkerContract.Tariff.Name. |
| `--coworker-contract-tariff-is-virtual-office` | bool | Display value for CoworkerContract.Tariff.IsVirtualOffice. |
| `--coworker-contract-tariff-request-aml-check` | bool | Display value for CoworkerContract.Tariff.RequestAmlCheck. |
| `--coworker-contract-coworker-full-name` | string | Display value for CoworkerContract.Coworker.FullName. |
| `--coworker-id` | long | Optional ID of the customer record that represents this contact. Contacts the customer adds from the portal are linked to the contract holder, and generating identity checks for a director whose Email differs from the linked customer's links the location's customer with the director's email instead, creating one when none exists. Identity checks are filed under this customer, or under the contract holder when it is empty. |
| `--coworker-full-name` | string | Display value for Coworker.FullName. |
| `--coworker-company-name` | string | Display value for Coworker.CompanyName. |
| `--coworker-billing-name` | string | Display value for Coworker.BillingName. |
| `--coworker-email` | string | Display value for Coworker.Email. |
| `--coworker-active` | bool | Display value for Coworker.Active. |
| `--email` | string | Email address of a Director or NominatedRecipient. For a director it must be the person's own address: generating identity checks links the location's customer with this email, creating a customer and user account when none exists. Leave empty for a CompanyAlias or a ScreenedCompany. |
| `--full-name` | string | Required. The person's full name for a Director or NominatedRecipient, the company or trading name for a CompanyAlias, or the registered company name for a ScreenedCompany; staff match the names on incoming mail against it. |
| `--date-of-birth` | DateTime | Date of birth of a Director or NominatedRecipient, as a calendar date (the time is ignored). A director's details are incomplete without it, and AML screening sends it as the birth date. Not used for a CompanyAlias. |
| `--from-date-of-birth` | range | |
| `--to-date-of-birth` | range | |
| `--address` | string | Street lines of a Director's home address. A director's details are incomplete until Address, CityName, State, PostCode and CountryId are all set. Nominated recipients keep their forwarding addresses in the Nexudus.VO.ForwardingAddresses custom field instead, and company aliases have no address. |
| `--post-code` | string | Post or ZIP code of a Director's home address, up to 15 characters; required for complete director details. |
| `--city-name` | string | City of a Director's home address, up to 50 characters; required for complete director details. |
| `--state` | string | State, province or region of a Director's home address; required for complete director details. |
| `--country-id` | long | ID of the country of a Director's home address; required for complete director details. |
| `--country-name` | string | Display value for Country.Name. |
| `--phone-number` | string | Optional phone number of a Director or NominatedRecipient. |
| `--notes` | string | Optional internal staff notes about this contact; they are not shown to the customer. |
| `--contract-contact-type` | enum | Kind of contact, which decides the details it needs. Director (the default) is a company director or beneficial owner: it needs a date of birth and a full home address, and identity, address and AML checks run on it. CompanyAlias is another company or trading name the customer receives mail under and needs only FullName. NominatedRecipient is a person authorised to receive the company's mail, with forwarding addresses in the Nexudus.VO.ForwardingAddresses custom field. ScreenedCompany is the customer's own company, created by the system for AML screening against sanctions lists: one per contract at most, with FullName, CountryId and RegistrationNumber, and no identity checks. |
| `--aml-check-status` | enum | Read-only AML screening result for a Director or ScreenedCompany: NotStarted, Pending, Clear, PotentialMatch, ConfirmedMatch, Error or ManuallyCleared. Directors and the ScreenedCompany row are screened, and only when the contract's plan enables AML checks. Screening runs when identity checks are generated for the whole contract, when the customer starts it from the portal, or when staff re-run it; staff clear or confirm a potential match from the contract's AML checks. |
| `--aml-check-date` | DateTime | Read-only UTC date and time the latest AML screening started. |
| `--from-aml-check-date` | range | |
| `--to-aml-check-date` | range | |
| `--aml-open-sanctions-score` | decimal | Read-only highest OpenSanctions match score from the latest screening, from 0 to 1. A score at or above the plan's AmlCheckScoreThreshold (0.7 when it is not set) makes the status PotentialMatch. |
| `--from-aml-open-sanctions-score` | range | |
| `--to-aml-open-sanctions-score` | range | |
| `--aml-open-sanctions-response` | string | Read-only raw JSON response from the latest OpenSanctions screening, kept for staff review. |
| `--aml-pappers-response` | string | Read-only raw JSON response from the latest Pappers company-officer search, kept for staff review. |
| `--aml-pappers-status` | string | Read-only Pappers result. With a registered company selected on the contract: Verified (the director is a current officer in the stored registry record), NotAnOfficer (typed by hand and not in the record), or Registry (the ScreenedCompany row is the registered company itself). NotListed means no company was found in the registry, so staff review it. Older contracts without a selected company: Verified (the director is an officer of a company named like the customer's billing name), NoMatch, NotFound, NoBillingName (the customer has no billing name to compare), or CountryNotCovered. |
| `--aml-notes` | string | Read-only AML notes: the error message when screening fails, or the staff note recorded when a match is confirmed. Not shown to the customer. |
| `--aml-cleared-by` | string | Read-only email of the user who manually cleared the AML result. |
| `--aml-cleared-on` | DateTime | Read-only UTC date and time the AML result was manually cleared. |
| `--from-aml-cleared-on` | range | |
| `--to-aml-cleared-on` | range | |
| `--registry-officer-key` | string | Read-only key of the company registry officer this director was created from (a hash of the officer's name, date of birth and appointment date, since the registry has no officer ID). Empty for contacts typed by hand. |
| `--role` | string | Optional role of a Director, as the company registry gives it in its own language (for example Director or Gérant). |
| `--registry-date-of-birth` | string | Read-only date of birth of a Director as the company registry gives it: YYYY-MM-DD, or only YYYY-MM in registries that publish the month and year. AML screening uses it when DateOfBirth is empty. |
| `--nationality-id` | long | Optional ID of the country of a Director's nationality, from the company registry when it gives one. AML screening sends it as the nationality. |
| `--nationality-name` | string | Display value for Nationality.Name. |
| `--registration-number` | string | Read-only company registration number of a ScreenedCompany, sent to AML screening. Empty for other contact types. |
| `--from-created-on` | range | |
| `--to-created-on` | range | |
| `--from-updated-on` | range | |
| `--to-updated-on` | range | |

#### ContractContact sorting

| Option | Description |
| --- | --- |
| `--order-by <property>` | Property name to sort by |
| `--dir <0\|1>` | Sort direction: 0 = ascending, 1 = descending |

Default sort: `Id` ascending. If no `--order-by` is specified, the API returns results ordered by `Id` (ascending).

#### ContractContact create options

| Option | Type | Description |
| --- | --- | --- |
| `--coworker-contract-id` | long, required | ID of the customer contract this contact is registered on. Contacts are used on virtual office contracts and on contracts whose plan requests identity or AML checks, and the contract decides the contact's location and the customer who holds it. Set it when creating the contact; to register the same person on another contract, create a new contact there. |
| `--coworker-id` | long | Optional ID of the customer record that represents this contact. Contacts the customer adds from the portal are linked to the contract holder, and generating identity checks for a director whose Email differs from the linked customer's links the location's customer with the director's email instead, creating one when none exists. Identity checks are filed under this customer, or under the contract holder when it is empty. |
| `--email` | string | Email address of a Director or NominatedRecipient. For a director it must be the person's own address: generating identity checks links the location's customer with this email, creating a customer and user account when none exists. Leave empty for a CompanyAlias or a ScreenedCompany. |
| `--full-name` | string, required | Required. The person's full name for a Director or NominatedRecipient, the company or trading name for a CompanyAlias, or the registered company name for a ScreenedCompany; staff match the names on incoming mail against it. |
| `--date-of-birth` | DateTime | Date of birth of a Director or NominatedRecipient, as a calendar date (the time is ignored). A director's details are incomplete without it, and AML screening sends it as the birth date. Not used for a CompanyAlias. |
| `--address` | string | Street lines of a Director's home address. A director's details are incomplete until Address, CityName, State, PostCode and CountryId are all set. Nominated recipients keep their forwarding addresses in the Nexudus.VO.ForwardingAddresses custom field instead, and company aliases have no address. |
| `--post-code` | string | Post or ZIP code of a Director's home address, up to 15 characters; required for complete director details. |
| `--city-name` | string | City of a Director's home address, up to 50 characters; required for complete director details. |
| `--state` | string | State, province or region of a Director's home address; required for complete director details. |
| `--country-id` | long | ID of the country of a Director's home address; required for complete director details. |
| `--phone-number` | string | Optional phone number of a Director or NominatedRecipient. |
| `--notes` | string | Optional internal staff notes about this contact; they are not shown to the customer. |
| `--contract-contact-type` | enum, required | Kind of contact, which decides the details it needs. Director (the default) is a company director or beneficial owner: it needs a date of birth and a full home address, and identity, address and AML checks run on it. CompanyAlias is another company or trading name the customer receives mail under and needs only FullName. NominatedRecipient is a person authorised to receive the company's mail, with forwarding addresses in the Nexudus.VO.ForwardingAddresses custom field. ScreenedCompany is the customer's own company, created by the system for AML screening against sanctions lists: one per contract at most, with FullName, CountryId and RegistrationNumber, and no identity checks. |
| `--role` | string | Optional role of a Director, as the company registry gives it in its own language (for example Director or Gérant). |
| `--nationality-id` | long | Optional ID of the country of a Director's nationality, from the company registry when it gives one. AML screening sends it as the nationality. |

#### ContractContact update options

| Option | Type | Description |
| --- | --- | --- |
| `--coworker-contract-id` | long | ID of the customer contract this contact is registered on. Contacts are used on virtual office contracts and on contracts whose plan requests identity or AML checks, and the contract decides the contact's location and the customer who holds it. Set it when creating the contact; to register the same person on another contract, create a new contact there. |
| `--coworker-id` | long | Optional ID of the customer record that represents this contact. Contacts the customer adds from the portal are linked to the contract holder, and generating identity checks for a director whose Email differs from the linked customer's links the location's customer with the director's email instead, creating one when none exists. Identity checks are filed under this customer, or under the contract holder when it is empty. |
| `--email` | string | Email address of a Director or NominatedRecipient. For a director it must be the person's own address: generating identity checks links the location's customer with this email, creating a customer and user account when none exists. Leave empty for a CompanyAlias or a ScreenedCompany. |
| `--full-name` | string | Required. The person's full name for a Director or NominatedRecipient, the company or trading name for a CompanyAlias, or the registered company name for a ScreenedCompany; staff match the names on incoming mail against it. |
| `--date-of-birth` | DateTime | Date of birth of a Director or NominatedRecipient, as a calendar date (the time is ignored). A director's details are incomplete without it, and AML screening sends it as the birth date. Not used for a CompanyAlias. |
| `--address` | string | Street lines of a Director's home address. A director's details are incomplete until Address, CityName, State, PostCode and CountryId are all set. Nominated recipients keep their forwarding addresses in the Nexudus.VO.ForwardingAddresses custom field instead, and company aliases have no address. |
| `--post-code` | string | Post or ZIP code of a Director's home address, up to 15 characters; required for complete director details. |
| `--city-name` | string | City of a Director's home address, up to 50 characters; required for complete director details. |
| `--state` | string | State, province or region of a Director's home address; required for complete director details. |
| `--country-id` | long | ID of the country of a Director's home address; required for complete director details. |
| `--phone-number` | string | Optional phone number of a Director or NominatedRecipient. |
| `--notes` | string | Optional internal staff notes about this contact; they are not shown to the customer. |
| `--contract-contact-type` | enum | Kind of contact, which decides the details it needs. Director (the default) is a company director or beneficial owner: it needs a date of birth and a full home address, and identity, address and AML checks run on it. CompanyAlias is another company or trading name the customer receives mail under and needs only FullName. NominatedRecipient is a person authorised to receive the company's mail, with forwarding addresses in the Nexudus.VO.ForwardingAddresses custom field. ScreenedCompany is the customer's own company, created by the system for AML screening against sanctions lists: one per contract at most, with FullName, CountryId and RegistrationNumber, and no identity checks. |
| `--role` | string | Optional role of a Director, as the company registry gives it in its own language (for example Director or Gérant). |
| `--nationality-id` | long | Optional ID of the country of a Director's nationality, from the company registry when it gives one. AML screening sends it as the nationality. |

#### ContractContact PII fields

In non-interactive mode, these fields are tokenized in output. You can pass those tokens back into create/update options and the CLI resolves them before sending API requests.

| Option | Category | Token example |
| --- | --- | --- |
| `--coworker-contract-coworker-full-name` | `NAME` | `«PII:NAME:a3f2b1c9»` |
| `--coworker-full-name` | `NAME` | `«PII:NAME:a3f2b1c9»` |
| `--coworker-company-name` | `NAME` | `«PII:NAME:a3f2b1c9»` |
| `--coworker-billing-name` | `NAME` | `«PII:NAME:a3f2b1c9»` |
| `--coworker-email` | `EMAIL` | `«PII:EMAIL:a3f2b1c9»` |
| `--email` | `EMAIL` | `«PII:EMAIL:a3f2b1c9»` |
| `--full-name` | `NAME` | `«PII:NAME:a3f2b1c9»` |
| `--date-of-birth` | `DOB` | `«PII:DOB:a3f2b1c9»` |
| `--address` | `ADDRESS` | `«PII:ADDRESS:a3f2b1c9»` |
| `--post-code` | `ADDRESS` | `«PII:ADDRESS:a3f2b1c9»` |
| `--city-name` | `ADDRESS` | `«PII:ADDRESS:a3f2b1c9»` |
| `--state` | `ADDRESS` | `«PII:ADDRESS:a3f2b1c9»` |
| `--notes` | `BIO` | `«PII:BIO:a3f2b1c9»` |

Example:

`nexudus contractcontacts update <id> --coworker-contract-coworker-full-name "«PII:NAME:a3f2b1c9»" --agent`

### ContractContact (key fields)

`Id`, `CoworkerFullName`, `Email`, `FullName`, `ContractContactType`

#### ContractContact enum values

| Option | Valid values |
| ------ | ------------ |
| `--contract-contact-type` | `1` Director, `2` CompanyAlias, `3` NominatedRecipient |

<!-- END:GENERATED entity=ContractContacts -->
