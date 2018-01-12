**THIS GUIDE ABOUT USING THE WALLET! IF YOU HAVE NOT INSTALL THE WALLET, PLEASE DO SO HERE: https://github.com/koto-dev/koto/**

#  A quick note about terminology
Koto supports two different kinds of addresses, a private address (which begins with a z) is an address that uses zero-knowledge proofs and other cryptography to protect user privacy. There are also transparent addresses (which begin with a j and a k) that are similar to Bitcoin's addresses.

# Creating a Koto address
If you would like to send and receive Koto, you can generate an address to keep all your Koto safe!

### Generating a transparent address
Let's create a transparent Koto address!
> $ ./src/koto-cli getnewaddress

### Listing transparent addresses
> $ ./src/koto-cli getaddressesbyaccount ""


This command should show the address that was just created.

### Generating a private address
Let's now create a private Koto address!
> $ ./src/kotod z_getnewaddress

This should create a private address and stores its key in your local wallet file. Give this address to the sender!
#
**To get a list of all addresses in your wallet for which you have a spending key, run this command:**
> $ ./src/koto-cli z_listaddresses

You should see something like：                                                                              
> [                                                                                                      
    "zcA6qngiR3U7HxYopyTWkaDLwYBd83D5MT7Jb9gpgTzPLMZytzRbtdPP1Syv4RvRgHeoZrJWSask3DyfwXG9DGPMWMvX7aC",
    "zcBqWB8VDjVER7uLKb4oHp2v54v2a1jKd9o4FY7mdgQ3gDfG8MiZLvdQga8JK3t58yjXGjQHzMzkGUxSguSs6ZzqpgTNiZG"                     
]

# Sending Koto
If you would like to send Koto to an address, you can do so by doing:

**TRANSPARENT ADDRESS**                                                            
`$ ./src/koto-cli t_sendmany "TRANSPARENT_ADDRESS" "[{\"amount\": AMOUNT_OF_KOTO, \"address\": \"RECEIVER_ADDRESS"}]"`

**PRIVATE ADDRESS**                                                                       
`$ ./src/koto-cli z_sendmany "PRIVATE_ADDRESS" "[{\"amount\": AMOUNT_OF_KOTO, \"address\": \"RECEIVER_ADDRESS"}]"`

After waiting for about a minute or so, you can check and see if the operation has finished and produced a result:                  
`$ ./src/koto-cli z_getoperationresult`                                                                                         
`$ ./src/koto-cli t_getoperationresult`                                                                                
Example output:
> [
    {
        "id" : "opid-4eafcaf3-b028-40e0-9c29-137da5612f63",
        "status" : "success",
        "creation_time" : 1473439760,
        "result" : {
            "txid" : "3b85cab48629713cc0caae99a49557d7b906c52a4ade97b944f57b81d9b0852d"
        },
        "execution_secs" : 51.64785629
    }
]`










