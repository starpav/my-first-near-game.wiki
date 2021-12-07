## Features
Example implementation of a Fungible Token contract which uses near-contract-standards and simulation tests. This is a contract-only example.

## Getting Started
Since we are creating a P2E game, we need to create our own token.
The easiest way for us to do this is to take this example as a basis - https://examples.near.org/FT

## Pre-requisites
To develop Rust contracts you would need to:
* Install [Rustup](https://rustup.rs/):
```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```
* Add wasm target to your toolchain:
```bash
rustup target add wasm32-unknown-unknown
```
Download or clone this repository https://github.com/near-examples/FT

Now we needed add a new function in our contract so that the player in the future can collect coins in the game and earn money.
I found this example more useful for this task - https://github.com/near-examples/ft-tutorial/tree/main/ft-contract

Open `/FT/ft/src/lib.rs` and past this code on 78 line:

```
    #[payable]
    pub fn ft_mint(
        &mut self,
        receiver_id: AccountId,
        amount: U128,
    ) {
        //get initial storage usage
        assert!(
            amount.0 <= 1000, 
            "Cannot mint more than 1000 tokens"
        ); 

        let initial_storage_usage = env::storage_usage();

        let mut amount_for_account = self.token.accounts.get(&receiver_id).unwrap_or(0); 
        amount_for_account += amount.0; 

        self.token.accounts.insert(&receiver_id, &amount_for_account);
        self.token.total_supply = self
            .token    
            .total_supply
            .checked_add(amount.0)
            .unwrap_or_else(|| env::panic(b"Total supply overflow"));

        //refund any excess storage
        let storage_used = env::storage_usage() - initial_storage_usage;
        let required_cost = env::storage_byte_cost() * Balance::from(storage_used);
        let attached_deposit = env::attached_deposit();

        assert!(
            required_cost <= attached_deposit,
            "Must attach {} yoctoNEAR to cover storage", required_cost
        );

        let refund = attached_deposit - required_cost;
        if refund > 1 {
            Promise::new(env::predecessor_account_id()).transfer(refund);
        }
    }
```

And add "buy_tokens" and "send_tokens" (I use this example - https://github.com/monocrowd/near-ft-transfer/blob/main/contract/src/)
that our players can buy first coin and can pay for starting a game.
31 line
```
    owner_id: AccountId,
```

71 line
```
            owner_id: owner_id.clone().into(),
```

121 line
```
    #[payable]
    pub fn buy_tokens(&mut self, account_id: ValidAccountId) {
        if self.token.accounts.get(account_id.as_ref()).is_none() {
            // NOTE: if account already register, it will refunding the all the deposit!! and proceed
            self.storage_deposit(Some(account_id.clone()), None);
        }
        self.token.internal_transfer(
            &self.owner_id,
            account_id.as_ref(),
            100 * u128::pow(10, 8),
            None,
        );
    }

    #[payable]
    pub fn send_tokens(&mut self, receiver_id: ValidAccountId, amount: U128) {
        let sender = env::predecessor_account_id();

        // NOTE: if account already register, it will refunding the all the deposit!! and proceed
        self.storage_deposit(Some(receiver_id.clone()), None);

        self.token
            .internal_transfer(&sender, receiver_id.as_ref(), amount.into(), None);
        //self.token.ft_transfer(receiver_id, amount, None)
    }
```
Save and run command in terminal:

    ./build.sh

After compiling you can deploy this contract:

1. Log in your Near testnet account:

    near login
    
2. Create sub-account where we will deploy your smart contract in future:
> because only one smart contract can deployed on account and you can delete sub-account while testing a game
 
    near create-account firstapp.YOUR_ACCOUNT_NAME.testnet --masterAccount YOUR_ACCOUNT_NAME.testnet --initialBalance 10

> Btw also you can use `dev-deploy` (read more https://docs.near.org/docs/tools/near-cli#near-dev-deploy)

3. For convenience, we define the variables: 
    
    CONTRACT_NAME=firstapp.YOUR_ACCOUNT_NAME.testnet
    
    ID=YOUR_ACCOUNT_NAME.testnet

4. Now we are ready to deploy our smart contract on the blockchain:
    
    near deploy --wasmFile res/fungible_token.wasm --accountId $CONTRACT_NAME
    
 Congratulation you done first stage!

 Now we must initialization our smart contract before usage. 
 You can read more about metadata at 'nomicon.io'. Modify the parameters and create a token: 
 
    near call $CONTRACT_NAME new '{"owner_id": "'$ID'", "total_supply": "1000000000000000", "metadata": { "spec": "ft-1.0.0", "name": "Coin", "symbol": "CNM", "decimals": 8 }}' --accountId $ID
    
 Now every new account who want to use our smart contract must be registered (only once call `storage_deposit`):
 
    near call $CONTRACT_NAME storage_deposit '{}' --accountId ACCOUNT_ID.testnet --amount 0.00125
    
After that every new user can mint our token (we will need it in the future):

    near call $CONTRACT_NAME ft_mint '{ "receiver_id": "$ID", "amount": "32" }' --accountId $ID --gas 300000000000000
    
and we can check balance:

    near view $ID ft_balance_of '{"account_id": "'$ID'"}'
    
Ok, it is all with smart contract. 

```
/*!
Fungible Token implementation with JSON serialization.
NOTES:
  - The maximum balance value is limited by U128 (2**128 - 1).
  - JSON calls should pass U128 as a base-10 string. E.g. "100".
  - The contract optimizes the inner trie structure by hashing account IDs. It will prevent some
    abuse of deep tries. Shouldn't be an issue, once NEAR clients implement full hashing of keys.
  - The contract tracks the change in storage before and after the call. If the storage increases,
    the contract requires the caller of the contract to attach enough deposit to the function call
    to cover the storage cost.
    This is done to prevent a denial of service attack on the contract by taking all available storage.
    If the storage decreases, the contract will issue a refund for the cost of the released storage.
    The unused tokens from the attached deposit are also refunded, so it's safe to
    attach more deposit than required.
  - To prevent the deployed contract from being modified or deleted, it should not have any access
    keys on its account.
*/
use near_contract_standards::fungible_token::metadata::{
    FungibleTokenMetadata, FungibleTokenMetadataProvider, FT_METADATA_SPEC,
};
use near_contract_standards::fungible_token::FungibleToken;
use near_sdk::borsh::{self, BorshDeserialize, BorshSerialize};
use near_sdk::collections::LazyOption;
use near_sdk::json_types::{ValidAccountId, U128};
use near_sdk::{env, log, near_bindgen, AccountId, Balance, PanicOnDefault, Promise, PromiseOrValue};

near_sdk::setup_alloc!();

#[near_bindgen]
#[derive(BorshDeserialize, BorshSerialize, PanicOnDefault)]
pub struct Contract {
    owner_id: AccountId,
    token: FungibleToken,
    metadata: LazyOption<FungibleTokenMetadata>,
}

const DATA_IMAGE_SVG_NEAR_ICON: &str = "data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 288 288'%3E%3Cg id='l' data-name='l'%3E%3Cpath d='M187.58,79.81l-30.1,44.69a3.2,3.2,0,0,0,4.75,4.2L191.86,103a1.2,1.2,0,0,1,2,.91v80.46a1.2,1.2,0,0,1-2.12.77L102.18,77.93A15.35,15.35,0,0,0,90.47,72.5H87.34A15.34,15.34,0,0,0,72,87.84V201.16A15.34,15.34,0,0,0,87.34,216.5h0a15.35,15.35,0,0,0,13.08-7.31l30.1-44.69a3.2,3.2,0,0,0-4.75-4.2L96.14,186a1.2,1.2,0,0,1-2-.91V104.61a1.2,1.2,0,0,1,2.12-.77l89.55,107.23a15.35,15.35,0,0,0,11.71,5.43h3.13A15.34,15.34,0,0,0,216,201.16V87.84A15.34,15.34,0,0,0,200.66,72.5h0A15.35,15.35,0,0,0,187.58,79.81Z'/%3E%3C/g%3E%3C/svg%3E";

#[near_bindgen]
impl Contract {
    /// Initializes the contract with the given total supply owned by the given `owner_id` with
    /// default metadata (for example purposes only).
    #[init]
    pub fn new_default_meta(owner_id: ValidAccountId, total_supply: U128) -> Self {
        Self::new(
            owner_id,
            total_supply,
            FungibleTokenMetadata {
                spec: FT_METADATA_SPEC.to_string(),
                name: "Example NEAR fungible token".to_string(),
                symbol: "EXAMPLE".to_string(),
                icon: Some(DATA_IMAGE_SVG_NEAR_ICON.to_string()),
                reference: None,
                reference_hash: None,
                decimals: 24,
            },
        )
    }

    /// Initializes the contract with the given total supply owned by the given `owner_id` with
    /// the given fungible token metadata.
    #[init]
    pub fn new(
        owner_id: ValidAccountId,
        total_supply: U128,
        metadata: FungibleTokenMetadata,
    ) -> Self {
        assert!(!env::state_exists(), "Already initialized");
        metadata.assert_valid();
        let mut this = Self {
            owner_id: owner_id.clone().into(),
            token: FungibleToken::new(b"a".to_vec()),
            metadata: LazyOption::new(b"m".to_vec(), Some(&metadata)),
        };
        this.token.internal_register_account(owner_id.as_ref());
        this.token.internal_deposit(owner_id.as_ref(), total_supply.into());
        this
    }

    #[payable]
    pub fn ft_mint(
        &mut self,
        receiver_id: AccountId,
        amount: U128,
    ) {
        //get initial storage usage
        assert!(
            amount.0 <= 1000, 
            "Cannot mint more than 1000 tokens"
        ); 

        let initial_storage_usage = env::storage_usage();

        let mut amount_for_account = self.token.accounts.get(&receiver_id).unwrap_or(0); 
        amount_for_account += amount.0; 

        self.token.accounts.insert(&receiver_id, &amount_for_account);
        self.token.total_supply = self
            .token    
            .total_supply
            .checked_add(amount.0)
            .unwrap_or_else(|| env::panic(b"Total supply overflow"));

        //refund any excess storage
        let storage_used = env::storage_usage() - initial_storage_usage;
        let required_cost = env::storage_byte_cost() * Balance::from(storage_used);
        let attached_deposit = env::attached_deposit();

        assert!(
            required_cost <= attached_deposit,
            "Must attach {} yoctoNEAR to cover storage", required_cost
        );

        let refund = attached_deposit - required_cost;
        if refund > 1 {
            Promise::new(env::predecessor_account_id()).transfer(refund);
        }

    }

    #[payable]
    pub fn buy_tokens(&mut self, account_id: ValidAccountId) {
        if self.token.accounts.get(account_id.as_ref()).is_none() {
            // NOTE: if account already register, it will refunding the all the deposit!! and proceed
            self.storage_deposit(Some(account_id.clone()), None);
        }
        self.token.internal_transfer(
            &self.owner_id,
            account_id.as_ref(),
            100 * u128::pow(10, 8),
            None,
        );
    }

    #[payable]
    pub fn send_tokens(&mut self, receiver_id: ValidAccountId, amount: U128) {
        let sender = env::predecessor_account_id();

        // NOTE: if account already register, it will refunding the all the deposit!! and proceed
        self.storage_deposit(Some(receiver_id.clone()), None);

        self.token
            .internal_transfer(&sender, receiver_id.as_ref(), amount.into(), None);
        //self.token.ft_transfer(receiver_id, amount, None)
    }

    fn on_account_closed(&mut self, account_id: AccountId, balance: Balance) {
        log!("Closed @{} with {}", account_id, balance);
    }

    fn on_tokens_burned(&mut self, account_id: AccountId, amount: Balance) {
        log!("Account @{} burned {}", account_id, amount);
    }
}

near_contract_standards::impl_fungible_token_core!(Contract, token, on_tokens_burned);
near_contract_standards::impl_fungible_token_storage!(Contract, token, on_account_closed);

#[near_bindgen]
impl FungibleTokenMetadataProvider for Contract {
    fn ft_metadata(&self) -> FungibleTokenMetadata {
        self.metadata.get().unwrap()
    }
}

#[cfg(all(test, not(target_arch = "wasm32")))]
mod tests {
    use near_sdk::test_utils::{accounts, VMContextBuilder};
    use near_sdk::MockedBlockchain;
    use near_sdk::{testing_env, Balance};

    use super::*;

    const TOTAL_SUPPLY: Balance = 1_000_000_000_000_000;

    fn get_context(predecessor_account_id: ValidAccountId) -> VMContextBuilder {
        let mut builder = VMContextBuilder::new();
        builder
            .current_account_id(accounts(0))
            .signer_account_id(predecessor_account_id.clone())
            .predecessor_account_id(predecessor_account_id);
        builder
    }

    #[test]
    fn test_new() {
        let mut context = get_context(accounts(1));
        testing_env!(context.build());
        let contract = Contract::new_default_meta(accounts(1).into(), TOTAL_SUPPLY.into());
        testing_env!(context.is_view(true).build());
        assert_eq!(contract.ft_total_supply().0, TOTAL_SUPPLY);
        assert_eq!(contract.ft_balance_of(accounts(1)).0, TOTAL_SUPPLY);
    }

    #[test]
    #[should_panic(expected = "The contract is not initialized")]
    fn test_default() {
        let context = get_context(accounts(1));
        testing_env!(context.build());
        let _contract = Contract::default();
    }

    #[test]
    fn test_transfer() {
        let mut context = get_context(accounts(2));
        testing_env!(context.build());
        let mut contract = Contract::new_default_meta(accounts(2).into(), TOTAL_SUPPLY.into());
        testing_env!(context
            .storage_usage(env::storage_usage())
            .attached_deposit(contract.storage_balance_bounds().min.into())
            .predecessor_account_id(accounts(1))
            .build());
        // Paying for account registration, aka storage deposit
        contract.storage_deposit(None, None);

        testing_env!(context
            .storage_usage(env::storage_usage())
            .attached_deposit(1)
            .predecessor_account_id(accounts(2))
            .build());
        let transfer_amount = TOTAL_SUPPLY / 3;
        contract.ft_transfer(accounts(1), transfer_amount.into(), None);

        testing_env!(context
            .storage_usage(env::storage_usage())
            .account_balance(env::account_balance())
            .is_view(true)
            .attached_deposit(0)
            .build());
        assert_eq!(contract.ft_balance_of(accounts(2)).0, (TOTAL_SUPPLY - transfer_amount));
        assert_eq!(contract.ft_balance_of(accounts(1)).0, transfer_amount);
    }
}
```

***

[Back to main page](https://github.com/starpav/my-first-near-game/wiki)

***
[Go to the Part 2](https://github.com/starpav/my-first-near-game/wiki/Part-2.-Game-is-alive.)