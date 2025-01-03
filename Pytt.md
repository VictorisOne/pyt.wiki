txn = (
    client.trx.transfer(sender[0], taker[0], 1_000_000)
    .memo("test memo")
    .build()
    .sign(PrivateKey(bytes.fromhex(sender[1]))) 
)
