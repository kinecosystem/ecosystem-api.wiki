# Digital Service On Boarding


# Admin Site / Manual On-Boarding

New DS added by partnership team.

DS should receive the following from Ecosystem team:



*   **app_id** - used internally by the SDK to colour transactions (later KRE)
*   **iss** (JWT issuer) - used by DS inside JWT it creates for native flows (same as app_id)
*   **Kin JWT signing keys** - used by DS to verify Kin JWTs

Optionally - for fast integration and small scale testing (non JWT):



*   **api_key** - a randomly generated string uniquely identifying the DS
*   **whitelist** of user ids or **limit** of number of users that can register

Ecosystem team should receive the following from DS:



*   **DS JWT signing keys** - used by Kin to verify DS JWTs


# Register


## Configuration

Which registration modes should be open - JWT, whitelist, both.


## With whitelist (API_KEY)

To use a whitelist, the DS will have to provide the whitelist through the admin site or manual on boarding.

To use whitelist, the SDK should be configured to use **sign_in_type = whitelist** and pass in the **app_id**.


## With JWT (requires ES256 keys from DS)

To use JWT register, the DS server has to implement a JWT signing service (example on [https://github.com/kinecosystem/jwt-service](https://github.com/kinecosystem/jwt-service)).

The JWT service will sign register JWT and pass it to the client, which will pass it into the SDK.


# 


# Create a DS Wallet

**_Not available yet_**

Through the admin site, the DS can create a wallet. The private key will be stored in a secure manner on Kin marketplace internally.

When a DS wants to withdraw Kin (from a spend offer), it will do so through the admin site - the site will transfer ERC20 Kin/ USD instead of Stellar Kin.

This same functionality can be used to withdraw the daily KRE reward.


# Marketplace Offers

**_Not available yet_**

There are predefined offers (dunkin donuts, and blackhawk coupons) that can be chosen from - the wallet addresses can't be changed.

The DS can also create a new offer in the marketplace that is owned by the DS and includes their own wallet (the wallet can be created through the admin site).

The DS, will enter all information into a form (similar to Noa's CSV) and publish it.


# Native Offers


## Configuration

For native offers, JWT signing keys need to be exchanged.

The DS should provide a list of ES256 keys and their ids that will be used to sign **earn/spend/pay_to_user** JWTs.

Kin will provide (maybe even publicly publish) the list of ES256 keys and their ids that will be used to sign **payment_confirmation** JWTs.


## Native Offers

For native offers the DS doesn't need to predefine anything.

When Kin server receives an earn/spend JWT, it will read all information needed from the JWT payload (including title, description, offer_id) to create an order history item for the user.

Caps are controlled by the DS using a **nonce** in the earn/spend JWT (**_nonce is not currently supported_**). A user can only use a **nonce** once per **offer_id**.


### Native Spend

For spend, a new wallet will be created on a new incoming spend offer based on logic defined by Kin ecosystem service. Or use one of the already existing wallets based on internal logic (**_not available yet_**). All Kin for this offer will be sent to this wallet.

Kin will provide a monitoring dashboard over the blockchain to view all digital services transactions with offer_id and user_ids.

The **payment_confirmation** JWT will include the necessary information needed to retrace the payment on the blockchain to enable auditing by the digital service or legal teams.


### Native Earn

The DS will define the amount of funds to allocate per **offer_id**. A wallet will be created by Kin and will contain the whole amount and will be used to pay users.

The **earn** JWT includes the **offer_id** which will help determine which funds to use.


### P2P

Similar to native spend, without predefining, the DS needs to encode the required data into a JWT, with the attached. The **pay_to_user** JWT includes the sender and receiver user ids, and a title, description for each sender and recipient, in addition to **offer_id** and amount.


## Predefined Native Offers

**_Not available yet_**

If a DS wants us to manage caps for a specific offer, or reduce the amount of data in the JWT payload, he can choose to use a predefined native offer.

The DS defines the title, description, caps and amount.

The wallet is also defined/ created.

The JWT, will only include the **offer_id** (no need for order description, title, amount, wallet).


### Native Spend (predefined)

No additional configuration


### Native Earn (predefined)

After defining caps and amount, the DS will be requested to send at least Kin of **cap.total X amount** to the wallet attached to the offer to enable the offer.