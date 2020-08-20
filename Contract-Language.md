### Introduction


DFD contract language is a Lua-like language of DFD blockchain, which is a static strongly-typed programming language.



### Basic Syntax


####  Statement

* A semicolon at the end of a code can be omitted (usually omitted) if it does not cause syntax ambiguity
* A function can either return a value or not return a value,for example

```
let abc = function (a: number)
    if a > 0 then
        return
    else
        return 1
    end
end

```


* `--` The rest of the lines that are attached to the minus sign are the comments

* `--[[` and `--]]` The multi-line text in the middle is also comments



####  Keyword


The keyword used in glua syntax cannot be used as variable name, function name, event name, etc

The list of keywords is shown below：


```
if  else    elseif   while   until   repeat
end     function     true   false     then
return  and     or   not     nil     local  offline
in  goto  for     do  break    emit

```


####  Operators

* `+` addition



* `-` subtraction
* `*` multiplication
* `/` Floating point division
* `//` Division, but the result is going down
* `%` Modulus operation，Division remainder
* `^` power operation
* `~=` Not equal to
* `=` assignment operation
* `..` String concatenation operator, which can be used to connect two strings
* `==` Equal to compare
* `>` greater than
* `<` less than
* `>=` great than or equal to
* `<=` less than or equal to
* `&` bit AND operation
* `|` bit OR operation
* `~` bit Negation operation
* `>>` bit MoveRight
* `<<` bit MoveLeft
* `#` An array or string length operator，for example,#array




#### Flow Control


if/else


```
var a = {}
if false then
    print('false')
elseif nil then
    print('ni')
elseif 2 > 1 then
    print('2>1')
elseif a then
    print('a')
else
    print('else')
end
```


for

```
for v=1,10,2 do
    print(v)
end
```



while/break


```
var a = 1
while a < 10 do
    a = a + 1
    print(a)
    if a > 8 then
        break
    end
end
```


### Built-in function of contract


### Built-in function of contract


#### transfer_from_contract_to_address

Use the global function `transfer_from_contract_to_address` to transfer an amount of an asset to an address from the current contract (the contract where the function calls the code).The first argument is the destination address，The second parameter is asset name "DFD"，The third parameter is transfer amount with precision (amount * precision), must be positive.

#### get_chain_now

Use the global function `get_chain_now` to get the current time on the blockchain.No input parameters.


#### get_header_block_num

Use the global function `get_header_block_num` to get the block number of the previous block.


#### transfer_from_contract_to_public_account

Use global function `transfer_from_contract_to_public_account(to_account_name: string, asset_type: string, amount: int)` to transfer from the current contract to the account name on the chain.


#### get_current_contract_address

Use the global function `get_current_contract_address` to get the contract address where it is called. No input parameters.


The global variable caller stores the public key of the user who call the contract. The global variable caller_address stores the account address of the user who call the contract
When transfer to contract, If the contract defines `on_deposit`(The parameter is the transfer amount), the API will be called after the transfer occurs. And ensure that the transfer and trigger this API is atomic. If failed, the overall rollback, transfer failure.
Use the statement emit EventName(arg: string) to throw an event. emit is a keyword. Write the event name as needed into EventName, Recorded by the block chain. Other nodes to sync to emit triggered event can call the local settings callback.



### Contract Example

asset contract (https://github.com/dfdchain/contract/blob/master/DUSD.lua)


### How to Compile

https://github.com/dfdchain/compiler_bin


### Contract Register and Call

https://github.com/dfdchain/dfd_project/wiki/Smart-Contract-API




