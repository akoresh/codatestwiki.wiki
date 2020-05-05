# What is Coda?
Coda is the first cryptocurrency protocol with a succinct blockchain. Current cryptocurrencies like Bitcoin and Ethereum store hundreds of gigabytes of data, and as time goes on, their blockchains will only increase in size. With Coda however, no matter how much the usage grows, the blockchain always stays the same size - about ~20 kilobytes (the size of a few tweets). This means Coda can be accessed trustlessly from any device, including phones and browsers, and enables frictionless integration of cryptocurrency into applications for developers.

This breakthrough is made possible due to **zk-SNARKs** - a type of succinct cryptographic proof. Each time a Coda node produces a new block, it also generates a SNARK proof verifying that the block was valid. All nodes in the network can then store just this proof moving forward, and don't need to worry about the raw block data. By not having to worry about block sizes, the Coda protocol enables vastly higher throughput in the network, and enables a blockchain that is decentralized at scale.

What does that mean though? `Well, think about every time you type in a password when you login to a website. The company/service you’re using needs to know who you are, and you send them your password to let them know, “hey I am who I say I am”. The issue arises because each time you hit submit on the login form, you’re trusting that company to properly encrypt and store your password. And when they don’t, you’re screwed.`

SNARKs flip this dynamic. With SNARKs, I can simply send a small proof guaranteeing “I am who I say I am”, and the company can verify this without doubt - without ever knowing any sensitive information like your password. In essence, you can perform some action on your computer, and then generate a SNARK proof, and the receiving party will know that you did it with integrity. If this sounds like magic, then strap in - because it will revolutionize the future, and we’re just in the very early days.

# Coda economics
Most cryptocurrency protocols have at least two roles in their networks: 
1) those who verify every transaction in the network, often called full nodes, stakers, or miners; 
2) those who trust third parties to verify transactions for them, such as light clients. 
As these protocols gain adoption, it becomes increasingly expensive to verify the ledger, so more participants become priced out of the first group and pushed into to the second. For example, even though Bitcoin has averaged less than 1.5 transactions per second historically, a new member of the network must verify nearly 500,000,000 transactions in order to have full-node security. This problem is compounded in some proposed cryptocurrencies, which claim to have 10x-100,000x the transaction throughput of Bitcoin, and therefore generate gigabytes or terabytes of data every week under peak loads. In contrast, Coda has constant resource requirements: regardless of how many transactions the network has processed, users can fully verify the current state with just a small zk-SNARK. To support this, Coda has three roles in the network, each incentivized to participate by different mechanisms.

## 1. Verifiers
Because Coda uses recursive zk-SNARKs to continuously prove state validity, full-node security is achieved by simply downloading a zk-SNARK, which is around a few hundred bytes and takes a few milliseconds of compute to verify. The zk-SNARK certifies consensus information and a Merkle root to a recent ledger state. At this point, verifiers can request Merkle paths to relevant parts of the state. By checking the Merkle path, verifiers ensure that the parts of the state they care about (such as their account balances) are indeed contained within the same ledger that’s certified by the zk-SNARK.
## 2. Block Producers
Block producers are akin to miners or stakers in other protocols. They are incentivized by protocol distributions in the form of block rewards or coinbase transactions, as well as network fees paid by users. Importantly, block producers are not incentivized by the threat of slashing in order to participate, as Coda uses Ouroboros[DGKR17]. In addition to directly staking, individuals can delegate their stake to another block producer. This allows the delegate to stake - but not send transactions - on another’s behalf.
Producer:
1) Stakes coda, is selected to produce a block;
2) Selects the least expensive snark bids for unsnarked txs and adds them to the queue;
3) Selects the least expensive snark bid & adds it to the queue;
4) Earns the transaction fees;
5) Pays the snarkers;
6) Earns the block rewards and the spread between the snarker bids & tx fees transaction.

## 3. Snarkers
They are network participants who produce zk-SNARKs that verify transactions. They are compensated by posting fees for doing so, called bids, and if their SNARKs are used in a block, the block producer pays out those fees from the total transaction fees. Given that many different Snarkers can post fees for a single transaction, and block producers are incentivized to minimize the fees they pay out for SNARK work, this naturally forms a marketplace where participants compete to produce the most cost-efficient zk-SNARK proofs.
Simply, Snarkers:
1) Recently added transactions;
2) Sets bids to sell the snarks at a competitive rate;
3) Earns what they bid if their snark is selected.
