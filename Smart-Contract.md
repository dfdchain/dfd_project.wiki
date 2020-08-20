# Smart Contract API


### Register contract

request
```
{
    "jsonrpc": "2.0",
    "id": "1",
    "method": "register_contract",
    "params": [
        "t0",
        "C:\dusd.gpc",        # uvm bytes code file
        "DFD",
        "10"                # contract fee
    ]
}
```



### Call contract

request
```
{
    "jsonrpc": "2.0",
    "id": "1",
    "method": "contract_call",
    "params": [
        "cUxba3ZeCmfET11ZWV8efb99QR7s4erKvG",      # contract address
        "t0",
        "init_token",              # contract call function name
        "USD,USD,10000,1",         # contract call function params
        "DFD",
        "1"              # contract fee
    ]
}
```




### Transfer to contract

request
```
{
    "jsonrpc": "2.0",
    "id": "1",
    "method": "wallet_transfer_to_contract",
    "params": [
        "2000",               # transfer amount
        "DFD",
        "t0",
        "cRH1DVQUudZD5UyV7jT6djtJbkDGWmerMt",     # contract address
        "1"                   # contract fee
    ]
}
```



### Call contract on local

request
```
{
    "jsonrpc": "2.0",
    "id": "1",
    "method": "contract_call_offline",
    "params": [
        "cUxba3ZeCmfET11ZWV8efb99QR7s4erKvG",        # contract address
        "t0",
        "balanceOf",                                # contract call function name
        "D88jKbK6Jx6T9DasDT2Jh2x8HRaLdMMZZ9"        # contract call function params
    ]
}
```

