_Note:  all units of tokens and Ethereum are in 1e18ths of a single coin.  They are not in whole coins._

# Functions which can be read
These functions do not require a transaction on the Ethereum blockchain.

## totalSypply() returns uint256
The total available HOM Coin supply.  Not to be confused with the circulating supply, the total supply includes coins that still have not been bought.

## getCirculatingSupply() returns uint256
Returns the amount of HOM Coin currently in circulation.

## symbol() returns string
HOM Coin symbol, should always be "HOM"

## lastTradedPrice() returns uint
The last price HOM Coin traded at on the smart contract, in HOM Coin per 1000000 Ether.

## balanceOf(address) returns uint [Alias of balances(address) returns uint]
Returns the HOM Coin balance of the given address.



# Function Hashes

```
{
    "66948833": "cancelOffer(uint64)",
    "6c1516e1": "PRICE_DENOMINATOR()",
    "3d5b8f88": "addHouse(string,uint32,uint8,uint8,uint8,uint16,uint32,uint64,uint32)",
    "7e07d3cf": "addresses(uint64)",
    "ea1d75b2": "allowOracleChange()",
    "dd62ed3e": "allowance(address,address)",
    "095ea7b3": "approve(address,uint256)",
    "70a08231": "balanceOf(address)",
    "27e235e3": "balances(address)",
    "ffbbd3f8": "base_price()",
    "287578ac": "bathrooms(uint64)",
    "54cdf0a2": "bedrooms(uint64)",
    "42966c68": "burn(uint256)",
    "d96a094a": "buy(uint256)",
    "04f8445c": "buyHouse(uint64)",
    "dc82eb9b": "cancelBuy(uint64)",
    "6552cbc7": "claimPayout(uint64)",
    "44f994aa": "database_owner()",
    "313ce567": "decimals()",
    "83197ef0": "destroy()",
    "27f1c8d6": "fee_div()",
    "0ae66820": "getBuyCost(uint256)",
    "2b112e49": "getCirculatingSupply()",
    "ced72f87": "getFee()",
    "a5a9ba8d": "getSellReturn(uint256)",
    "1cfa02a4": "get_tradable()",
    "bc481424": "house_type(uint64)",
    "25300a02": "lastTradedPrice()",
    "496850dc": "lot_size(uint64)",
    "7de3a7f1": "makeOffer(uint64,uint8,uint8,uint16,uint256,string,uint16,address)",
    "8b2987e0": "min_balance()",
    "fa427177": "min_fee()",
    "a0712d68": "mint(uint256)",
    "06fdde03": "name()",
    "79d7e8a7": "num_houses()",
    "715cf136": "num_offers()",
    "ec6eeeaf": "offer_acceptor(uint64)",
    "922f342b": "offer_escrow_end_unix_time(uint64)",
    "298255d4": "offer_escrow_unix_time(uint64)",
    "cab0345b": "offer_house(uint64)",
    "ec43e47d": "offer_price(uint64)",
    "4b7c6007": "offer_recipient(uint64)",
    "406e58d8": "offer_src(uint64)",
    "1cfe36fe": "oracle_adr()",
    "3cb4450c": "oracle_change_ready()",
    "8da5cb5b": "owner()",
    "8ca28120": "parcel_num(uint64)",
    "b0a92534": "resetHouseParams(uint64,uint32,uint8,uint8,uint8,uint16,uint32,uint64,uint32)",
    "e4849b32": "sell(uint256)",
    "8be9f0e2": "setFeeParams(uint256,uint256,uint256)",
    "4c69c00f": "setOracleAddress(address)",
    "91b7f5ed": "setPrice(uint256)",
    "ab6f9cb0": "sqfts(uint64)",
    "95d89b41": "symbol()",
    "18160ddd": "totalSupply()",
    "a9059cbb": "transfer(address,uint256)",
    "23b872dd": "transferFrom(address,address,uint256)",
    "642573c7": "year_built(uint64)",
    "a8e05712": "zipcode(uint64)"
}
```