# Exchange Doc


### Start DFD and enable Http-JsonRpc server listener:

```
./dfd --rpcuser=RPCUSER --rpcpassword=RPCPASS --httpdendpoint=HTTPListenEndpoint --data-dir=DataDir --server
```

eg.

```
./dfd --rpcuser=root --rpcpassword=root123 --httpdendpoint=127.0.0.1:8080 --data-dir=/home/dfd/dfd_data --server
```


URL (Basic Authentication)

```
http://RPCUSER:RPCPASS@HTTPListenEndpoint/rpc
```

eg.

```
http://root:root123@127.0.0.1:8080/rpc

or

http://127.0.0.1:8080/rpc (with HTTP header Authorization)
```



### RPC API:


###### blockchain related RPC API

* Query block best height

request
```
{
    "jsonrpc": "2.0",
    "params": [],
    "id": "2",
    "method": "blockchain_get_block_count"
}
```

response
```
{
    "id": "2",
    "result": 320264
}
```

* Query block information by block number or block id

request
```
{
    "jsonrpc": "2.0",
    "params": [
        "1000"
    ],
    "id": "1",
    "method": "blockchain_get_block"
}
```

response
```
{
    "id": "1",
    "result": {
        "previous": "a818e4febd40db17453ddb11aee172ab8f5e7709",
        "block_num": 1000,
        "timestamp": "2020-06-30T10:28:10",
        "transaction_digest": "c8cf12fe3180ed901a58a0697a522f1217de72d04529bd255627a4ad6164f0f0",
        "next_secret_hash": "d481d0db7e5c3cc65b1a63dff7abbc12b0e90da0",
        "previous_secret": "257fcbeb97210c3477e40ffd5f61154386f517b1",
        "delegate_signature": "20375a4dc9774a7921560e80ca002676ee814610ad6e8a9cdaf691e961f14c595c5b45d0611d63a760597a5f282caf49684f6c62365ba86c65760b66dbd2ee2e4e",
        "user_transaction_ids": [],
        "id": "7bf5388f1b042ca39b26a9c871a46747520ebb5e",
        "block_size": 166,
        "latency": 0,
        "signee_shares_issued": 0,
        "signee_fees_collected": 0,
        "signee_fees_destroyed": 0,
        "random_seed": "0000000000000000000000000000000000000000",
        "processing_time": 0
    }
}
```

* Get transaction detail information by transaction id


request
```
{
    "jsonrpc": "2.0",
    "params": [
        "c1917601577f167ca596832f29d18dabe21eef4b"
    ],
    "id": "1",
    "method": "blockchain_get_transaction"
}
```

response
```
{
    "id": "1",
    "result": [
        "c1917601577f167ca596832f29d18dabe21eef4b",
        {
            "trx": {
                "expiration": "2020-07-06T08:01:06",
                "dfd_account": "",
                "dfd_inport_asset": {
                    "amount": 0,
                    "asset_id": 0
                },
                "operations": [
                    {
                        "type": "withdraw_op_type",
                        "data": {
                            "balance_id": "DMzt3sgBKuzPQiU6HfE82Wp2uzMUUEpDE3",
                            "amount": 101000,
                            "claim_input_data": ""
                        }
                    },
                    {
                        "type": "deposit_op_type",
                        "data": {
                            "amount": 100000,
                            "condition": {
                                "asset_id": 0,
                                "slate_id": 0,
                                "type": "withdraw_signature_type",
                                "balance_type": "withdraw_common_type",
                                "data": {
                                    "owner": "DLvWBkAWcriQxvkD56Mty8oaidTqrdc7et"
                                }
                            }
                        }
                    }
                ],
                "result_trx_type": "origin_transaction",
                "result_trx_id": "0000000000000000000000000000000000000000",
                "signatures": [
                    "1c12c0ffb0fb32570d30072521b52c255eca6315dccae9f72ece8acd27ff2e763e694f8d15cb6a6104b5f9b46a40ff6838460857797ebc9155e678db3d5a7adc6a"
                ]
            },
            "signed_keys": [],
            "deposits": [
                [
                    0,
                    100000
                ]
            ],
            "withdraws": [
                [
                    0,
                    101000
                ]
            ],
            "contract_address": "",
            "yield": [],
            "deltas": [
                [
                    0,
                    [
                        [
                            0,
                            -101000
                        ]
                    ]
                ],
                [
                    1,
                    [
                        [
                            0,
                            100000
                        ]
                    ]
                ]
            ],
            "required_fees": {
                "amount": 0,
                "asset_id": 0
            },
            "alt_fees_paid": {
                "amount": 0,
                "asset_id": 0
            },
            "balance": [
                [
                    0,
                    1000
                ]
            ],
            "delegate_vote_deltas": [],
            "imessage_length": 0,
            "skipexec": true,
            "chain_location": {
                "block_num": 51598,
                "trx_num": 0
            }
        }
    ]
}
```


* Gets all the detailed transaction information for the specified block

request
```
{
    "jsonrpc": "2.0",
    "params": [
        51598
    ],
    "id": "1",
    "method": "blockchain_get_block_transactions"
}
```

response
```
{
    "id": "1",
    "result": [
        [
            "c1917601577f167ca596832f29d18dabe21eef4b",
            {
                "trx": {
                    "expiration": "2020-07-06T08:01:06",
                    "dfd_account": "",
                    "dfd_inport_asset": {
                        "amount": 0,
                        "asset_id": 0
                    },
                    "operations": [
                        {
                            "type": "withdraw_op_type",
                            "data": {
                                "balance_id": "DMzt3sgBKuzPQiU6HfE82Wp2uzMUUEpDE3",
                                "amount": 101000,
                                "claim_input_data": ""
                            }
                        },
                        {
                            "type": "deposit_op_type",
                            "data": {
                                "amount": 100000,
                                "condition": {
                                    "asset_id": 0,
                                    "slate_id": 0,
                                    "type": "withdraw_signature_type",
                                    "balance_type": "withdraw_common_type",
                                    "data": {
                                        "owner": "DLvWBkAWcriQxvkD56Mty8oaidTqrdc7et"
                                    }
                                }
                            }
                        }
                    ],
                    "result_trx_type": "origin_transaction",
                    "result_trx_id": "0000000000000000000000000000000000000000",
                    "signatures": [
                        "1c12c0ffb0fb32570d30072521b52c255eca6315dccae9f72ece8acd27ff2e763e694f8d15cb6a6104b5f9b46a40ff6838460857797ebc9155e678db3d5a7adc6a"
                    ]
                },
                "signed_keys": [],
                "deposits": [
                    [
                        0,
                        100000
                    ]
                ],
                "withdraws": [
                    [
                        0,
                        101000
                    ]
                ],
                "contract_address": "",
                "yield": [],
                "deltas": [
                    [
                        0,
                        [
                            [
                                0,
                                -101000
                            ]
                        ]
                    ],
                    [
                        1,
                        [
                            [
                                0,
                                100000
                            ]
                        ]
                    ]
                ],
                "required_fees": {
                    "amount": 0,
                    "asset_id": 0
                },
                "alt_fees_paid": {
                    "amount": 0,
                    "asset_id": 0
                },
                "balance": [
                    [
                        0,
                        1000
                    ]
                ],
                "delegate_vote_deltas": [],
                "imessage_length": 0,
                "skipexec": true,
                "chain_location": {
                    "block_num": 51598,
                    "trx_num": 0
                }
            }
        ]
    ]
}
```


* Gets transaction information with pretty print for the specified transaction (only support common transaction)

```
    common transaction: operation type in the transaction can only within these types  
        (withdraw_op_type) 
        (deposit_op_type)  
        (imessage_memo_op_type)
```



request
```
{
    "jsonrpc": "2.0",
    "params": [
        "c1917601577f167ca596832f29d18dabe21eef4b"
    ],
    "id": "1",
    "method": "blockchain_get_pretty_transaction"
}
```

response
```
{
    "id": "1",
    "result": {
        "is_virtual": false,
        "is_confirmed": true,
        "is_market": false,
        "is_market_cancel": false,
        "trx_id": "c1917601577f167ca596832f29d18dabe21eef4b",
        "block_num": 51598,
        "block_position": 0,
        "trx_type": 0,
        "ledger_entries": [
            {
                "from_account": "DLvWBkAWcriQxvkD56Mty8oaidTqrdc7et",
                "from_account_name": "",
                "to_account": "DLvWBkAWcriQxvkD56Mty8oaidTqrdc7et",
                "to_account_name": "",
                "amount": {
                    "amount": 100000,
                    "asset_id": 0
                },
                "memo": "",
                "running_balances": []
            }
        ],
        "fee": {
            "amount": 1000,
            "asset_id": 0
        },
        "timestamp": "2020-07-06T07:01:10",
        "expiration_timestamp": "2020-07-06T08:01:06"
    }
}
```


* Get balance info of the specified address


request
```
{
    "jsonrpc": "2.0",
    "params": ["D59pKfcGwkQW6BTX3NCTGska7WKV4eRnzX"],
    "id": "1",
    "method": "blockchain_list_address_balances"
}

```

response
```
{
    "id": "1",
    "result": [
        [
            "DGD3hK1eCiSEESHFoAXKWjevCJeDPgxZ2N",
            {
                "condition": {
                    "asset_id": 0,
                    "slate_id": 0,
                    "type": "withdraw_signature_type",
                    "balance_type": "withdraw_common_type",
                    "data": {
                        "owner": "D59pKfcGwkQW6BTX3NCTGska7WKV4eRnzX"
                    }
                },
                "balance": 26754,
                "deposit_date": "2020-08-06T06:09:01",
                "last_update": "2020-08-06T10:04:20",
                "meta_data": null
            }
        ]
    ]
}
```


###### network related RPC API

* Add or remove a node’s connection


request
```
{
    "jsonrpc": "2.0",
    "params": [
        "18.166.65.26:20110",
        "add"
    ],
    "id": "1",
    "method": "network_add_node"
}
```

response
```
{
    "id": "1",
    "result": null
}
```


* Get the information of each node that has been connected


request
```
{
    "jsonrpc": "2.0",
    "params": [
    ],
    "id": "1",
    "method": "network_get_peer_info"
}
```

response
```
{
    "id": "1",
    "result": [
        {
            "addr": "18.163.35.127:20110",
            "addrlocal": "192.168.1.82:20110",
            "services": "00000001",
            "lastsend": 1596708201,
            "lastrecv": 1596708201,
            "bytessent": 14128,
            "bytesrecv": 63328,
            "conntime": "2020-08-06T09:29:32",
            "pingtime": "",
            "pingwait": "",
            "version": "",
            "subver": "do_client",
            "inbound": false,
            "firewall_status": "not_firewalled",
            "startingheight": "",
            "banscore": "",
            "syncnode": "",
            "dfdcore_git_revision_sha": "7e7f255f185ffaf53397084f6ca747674088f176 (same as ours)",
            "dfdcore_git_revision_unix_timestamp": "2017-03-04T21:45:57",
            "dfdcore_git_revision_age": "3 years5 months ago (same as ours)",
            "fc_git_revision_sha": "GITDIR-NOTFOUND (different from ours)",
            "fc_git_revision_unix_timestamp": "1970-08-22T13:40:04",
            "fc_git_revision_age": "49 years ago (newer than ours)",
            "platform": "linux",
            "current_head_block_number": 320487,
            "current_head_block": "7c53e65374ba844d36830b97be30a34302f014ef",
            "current_head_block_time": "2020-08-06T10:03:20"
        },
        {
            "addr": "192.168.1.55:20110",
            "addrlocal": "192.168.1.82:20110",
            "services": "00000001",
            "lastsend": 1596708201,
            "lastrecv": 1596708201,
            "bytessent": 5417056,
            "bytesrecv": 79340112,
            "conntime": "2020-08-06T09:02:15",
            "pingtime": "",
            "pingwait": "",
            "version": "",
            "subver": "do_client",
            "inbound": true,
            "firewall_status": "not_firewalled",
            "startingheight": "",
            "banscore": "",
            "syncnode": "",
            "dfdcore_git_revision_sha": "7e7f255f185ffaf53397084f6ca747674088f176 (same as ours)",
            "dfdcore_git_revision_unix_timestamp": "2017-03-04T21:45:57",
            "dfdcore_git_revision_age": "3 years5 months ago (same as ours)",
            "fc_git_revision_sha": "0 (same as ours)",
            "fc_git_revision_unix_timestamp": "1970-01-01T00:00:00",
            "fc_git_revision_age": "50 years ago (same as ours)",
            "platform": "win32",
            "current_head_block_number": 320487,
            "current_head_block": "7c53e65374ba844d36830b97be30a34302f014ef",
            "current_head_block_time": "2020-08-06T10:03:20"
        },
        {
            "addr": "18.166.65.26:20110",
            "addrlocal": "192.168.1.82:20110",
            "services": "00000001",
            "lastsend": 1596708202,
            "lastrecv": 1596708202,
            "bytessent": 10224,
            "bytesrecv": 29728,
            "conntime": "2020-08-06T09:27:49",
            "pingtime": "",
            "pingwait": "",
            "version": "",
            "subver": "do_client",
            "inbound": false,
            "firewall_status": "not_firewalled",
            "startingheight": "",
            "banscore": "",
            "syncnode": "",
            "dfdcore_git_revision_sha": "7e7f255f185ffaf53397084f6ca747674088f176 (same as ours)",
            "dfdcore_git_revision_unix_timestamp": "2017-03-04T21:45:57",
            "dfdcore_git_revision_age": "3 years5 months ago (same as ours)",
            "fc_git_revision_sha": "GITDIR-NOTFOUND (different from ours)",
            "fc_git_revision_unix_timestamp": "1970-08-22T13:40:04",
            "fc_git_revision_age": "49 years ago (newer than ours)",
            "platform": "linux",
            "current_head_block_number": 320487,
            "current_head_block": "7c53e65374ba844d36830b97be30a34302f014ef",
            "current_head_block_time": "2020-08-06T10:03:20"
        },
        {
            "addr": "18.166.70.49:20110",
            "addrlocal": "192.168.1.82:20110",
            "services": "00000001",
            "lastsend": 1596708200,
            "lastrecv": 1596708200,
            "bytessent": 3488,
            "bytesrecv": 6512,
            "conntime": "2020-08-06T09:51:49",
            "pingtime": "",
            "pingwait": "",
            "version": "",
            "subver": "do_client",
            "inbound": false,
            "firewall_status": "not_firewalled",
            "startingheight": "",
            "banscore": "",
            "syncnode": "",
            "dfdcore_git_revision_sha": "7e7f255f185ffaf53397084f6ca747674088f176 (same as ours)",
            "dfdcore_git_revision_unix_timestamp": "2017-03-04T21:45:57",
            "dfdcore_git_revision_age": "3 years5 months ago (same as ours)",
            "fc_git_revision_sha": "GITDIR-NOTFOUND (different from ours)",
            "fc_git_revision_unix_timestamp": "1970-08-22T13:40:04",
            "fc_git_revision_age": "49 years ago (newer than ours)",
            "platform": "linux",
            "current_head_block_number": 320487,
            "current_head_block": "7c53e65374ba844d36830b97be30a34302f014ef",
            "current_head_block_time": "2020-08-06T10:03:20"
        }
    ]
}
```


* Get the local node information


request
```
{
    "jsonrpc": "2.0",
    "params": [],
    "id": "1",
    "method": "network_get_info"
}
```

response
```
{
    "id": "1",
    "result": {
        "listening_on": "0.0.0.0:20110",
        "node_public_key": "035d6504237b758faf35ae798c2e82164d35c2f1e74c22de0394db8d22665093ab",
        "node_id": "d55f297ed2105e6bbd6c9fa359f8c147cf50cf4e794c6d71b19b84f8aedaffbcd5",
        "firewalled": "firewalled"
    }
}
```



###### wallet related RPC API

* Create a wallet with the specified name


request
```
{
    "jsonrpc": "2.0",
    "params": [
        "wallet1",
        "11111111",
        ""
    ],
    "id": "1",
    "method": "wallet_create"
}
```

response
```
{
    "id": "1",
    "result": null
}
```


* Unlock the private key in the wallet to enable the payment operation


request
```
{
    "jsonrpc": "2.0",
    "params": [
        "3600",
        "11111111"
    ],
    "id": "1",
    "method": "wallet_unlock"
}
```

response
```
{
    "id": "1",
    "result": null
}
```


* Create an account


request
```
{
    "jsonrpc": "2.0",
    "params": [
        "account1"
    ],
    "id": "1",
    "method": "wallet_account_create"
}
```

response
```
{
    "id": "1",
    "result": "DEUQTGoW3szrVfNbnzgZNPAW6o5i4fEVqj"
}
```


* Check all relevant account information in the wallet


request
```
{
    "jsonrpc": "2.0",
    "params": [],
    "id": "1",
    "method": "wallet_list_accounts"
}
```

response
```
{
    "id": "1",
    "result": [
        {
            "index": 14,
            "id": 0,
            "name": "account1",
            "public_data": null,
            "owner_key": "D6VUX1gUqP1KGF3Uzvuf5gre4gFGMq6nrSDi9XNTu2ppbFnpFXv",
            "active_key_history": [
                [
                    "2020-08-06T10:12:04",
                    "D6f9pEba5Vn6L6rReDJNrn74oAsNxVte2XRkAP6kfAt97icjsnV"
                ]
            ],
            "registration_date": "1970-01-01T00:00:00",
            "last_update": "2020-08-06T10:12:04",
            "is_my_account": true,
            "approved": 0,
            "is_favorite": false,
            "block_production_enabled": false,
            "last_used_gen_sequence": 0,
            "private_data": null
        }
    ]
}
```




* Get the address of a local wallet or register an account in the chain


request
```
{
    "jsonrpc": "2.0",
    "params": [
        "account1"
    ],
    "id": "1",
    "method": "wallet_get_account_public_address"
}
```

response
```
{
    "id": "1",
    "result": "DEUQTGoW3szrVfNbnzgZNPAW6o5i4fEVqj"
}
```


* Obtain the private key according to the address of the local owned account or public key


request
```
{
    "jsonrpc": "2.0",
    "params": [
        "DEUQTGoW3szrVfNbnzgZNPAW6o5i4fEVqj"
    ],
    "id": "1",
    "method": "wallet_dump_private_key"
}
```

response
```
{
    "id": "1",
    "result": "5KS69Gz3Sqk6dQgojUXThgvMq7tUKAPxpCpvJs3prM78NbcQKVG"
}
```


* Import the private key into the local wallet and return the actual account it imported


request
```
{
    "jsonrpc": "2.0",
    "params": [
        "your private wif key",
        "account2",
        "true",
        "true"
    ],
    "id": "1",
    "method": "wallet_import_private_key"
}
```

response
```
{
    "id": "1",
    "result": null
}
```


### Create raw transaction, Sign transaction at local and Broadcast raw transaction

Use DFD java SDK (https://github.com/dfdchain/dfd_java_sdk)


