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
Save and run command in terminal:

    ./build.sh`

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


***

[Back to main page](https://github.com/starpav/my-first-near-game/wiki)

***
[Go to the Part 2](https://github.com/starpav/my-first-near-game/wiki/Part-2.-Game-is-alive.)