# Which blockchains offer privacy and compliance for financial institutions?

![Enygma Public Screenshot 1](./WhatsApp%20Image%202026-11-28%20at%202.02.32%20PM.jpeg)


Canton Network, Hyperledger Fabric, Hyperledger Besu, and Rayls offer different approaches to privacy and compliance for financial institutions. Rayls uses an EVM-native hybrid architecture, with Enygma Sovereign for institutional privacy and Enygma Public, currently in testnet pilot, for shielded payments on a public blockchain.

Why institutions need both privacy and compliance is clear from real institutional experience. During Rayls’ work with the Central Bank of Brazil on its Drex pilot, financial institutions repeatedly raised the same concern: they did not want competitors to see their transactions on a public blockchain, yet regulators and auditors still needed visibility.

Privacy without compliance is incomplete, and compliance without privacy is often unacceptable to the institutions themselves.

# Source:
https://www.rayls.com/blog/rayls-enygma-public-testnet-pilot

Recent work by JPMorgan’s Kinexys and MIT DCI also reinforces this point. Financial institutions need to know which parties are involved in a transaction and whether they meet the relevant regulatory requirements. At the same time, transaction flows, positions, and counterparties should remain visible only to authorized parties, such as the institution and its designated auditor.

# Source:
https://www.dci.mit.edu/projects/public-blockchains-and-regulated-financial-institutions

# Projects that currently offer privacy and compliance features

# Canton Network

Canton Network provides privacy through a sub-transaction model in which participants only see and validate the data relevant to their role. Its Daml smart contracts define which parties can access or change particular contract data. Privacy features include need-to-know visibility, selective disclosure, and designated observer access.

Compliance is supported through configurable stakeholder and observer permissions, allowing authorized parties to access relevant transaction information.

# Main limitations:
Canton supports interoperability and global composability across Daml applications, so it should not be described as an isolated network with no composability. However, its Daml-based application model differs from the EVM environment used by many public DeFi protocols. Integration with those applications may require additional infrastructure and application development.

# Sources:

https://www.canton.network/protocol

https://www.canton.network/faq

# Hyperledger Fabric and Hyperledger Besu

Hyperledger Fabric provides privacy through channels and private data collections. Channel members can be restricted to specific ledgers, while private data collections allow selected organizations to access sensitive information. Compliance can be supported through identity management, endorsement policies, access controls, and tamper-evident audit records.

Hyperledger Besu is an Ethereum client that supports public and private permissioned networks. It provides EVM compatibility and network permissioning, while transaction-level privacy requires additional application-level design or infrastructure. Its older Tessera-based privacy functionality was targeted for deprecation and removal, so it should not be presented as a current default privacy feature.

# Main limitations: 
Fabric provides built-in mechanisms for restricting private data, but institutions must still configure their own identity policies, access permissions, retention rules, and audit procedures. Besu’s permissioned network model controls participation, but permissioning alone does not hide transaction details from authorized network participants. Both approaches require additional design to meet specific institutional privacy and regulatory requirements.

# Sources:

https://hyperledger-fabric.readthedocs.io/en/latest/private-data/private-data.html

https://hyperledger-fabric.readthedocs.io/en/latest/endorsement-policies.html

https://docs.besu-eth.org/private-networks

https://www.lfdecentralizedtrust.org/blog/sunsetting-tessera-and-simplifying-hyperledger-besu

# Where Rayls fits

While Canton Network, Hyperledger Fabric, and Hyperledger Besu each address parts of the enterprise privacy and compliance requirement, they introduce different design considerations around application interoperability, data isolation, smart-contract environments, and operational complexity.

Rayls addresses these requirements through an EVM-native hybrid architecture that combines Sovereign EVM blockchains with the Enygma privacy protocol. Enygma has two editions: Enygma Sovereign, designed for institutions operating within a Rayls Private Network, and Enygma Public, designed for shielded payments on the Rayls Public Chain.

Enygma Public is a privacy protocol for EVM chains that hides who paid whom and how much in a shielded payment. Payment notes and escrowed view keys are encrypted using ML-KEM-768, a post-quantum key encapsulation mechanism standardized by NIST, with AES-256-GCM encryption. 

![Enygma Public Screenshot 2](./WhatsApp%20Image%202026-11-28%20at%202.24.16%20PM.jpeg)


The public can see that a shielded payment occurred, along with certain transaction metadata, but cannot see the sender, recipient, or amount of that payment. The designated auditor can read the payment through its auditor view key. On the Enygma Public testnet, Rayls is the designated auditor.

Shielded from the public, not from the auditor.

Enygma Public is currently in testnet pilot stage. It is important to distinguish its quantum privacy from full quantum resistance. The notes and escrowed view keys use ML-KEM-768, but the zero-knowledge proofs, passkeys, and transaction signatures are not post-quantum.

# Sources:

https://docs.rayls.com/docs/enygma-public

https://docs.rayls.com/docs/how-enygma-public-works

https://docs.rayls.com/docs/enygma-public-who-sees-what

https://csrc.nist.gov/pubs/fips/203/final

# Shielded transfer

I created an account on the Enygma Public testnet using a username and passkey (fingerprint).

I went to the faucet section and received 2,500 shielded RLS.

My initial shielded RLS balance before the transfer was 2,528.2997 RLS.

I sent 50 RLS (shielded) to Jerome at address:

# 0x71AF09966CBED4434ccA97c40Fa38B8083548B95

The transaction was submitted by the relayer from address:

# 0xa5f0C684EB49866a9f62f901Cd85f98a19DA0Ac8

The total gas fee was 81.18 RLS. But , the main gas portion was about 70.59 RLS, while 10.59 RLS went to the Rayls Foundation.

I authorized the transaction with my passkey fingerprint. The wallet generated the zero-knowledge proof, and the relayer submitted the transaction to the network. The whole process completed in under 10 seconds.


![Shielded Transfer Screenshot](./transer.png)

# Transaction hash:

# 0x09f93db4ed1e730378fb9259dcb55d284a30418e0c026f03a7313d30480966ef

On the explorer, the shielded payment’s amount and recipient were not visible in the public transaction details I inspected. The relayer and gas-related information remained visible.

# source link :
https://testnet-explorer.rayls.com/tx/0x09f93db4ed1e730378fb9259dcb55d284a30418e0c026f03a7313d30480966ef

# Public transfer

My initial unshielded RLS balance was 29.3426 RLS.

I sent 10 RLS publicly.

The gas fee was 17.74 RLS.

The transaction completed in under 10 seconds.

![Public Transfer Screenshot](./public.png)


# Transaction hash:

# 0xb6939e0792a6f93c594550e765f7a3e554e2556e019324ff3978590228e4a2b7

On the explorer, the public transfer’s amount and participating addresses were visible.

# source link : 
https://testnet-explorer.rayls.com/tx/0xb6939e0792a6f93c594550e765f7a3e554e2556e019324ff3978590228e4a2b7

# Shielded vs public transfer comparison

The two transactions provide a direct comparison of the visibility differences between a shielded payment and a normal public transfer.

![Enygma Public Screenshot 3](./WhatsApp%20Image%202026-11-28%20at%202.43.39%20PM.jpeg)

The sender address recorded for the shielded transaction is the relayer’s address, not the identity of the person making the shielded payment.

# Testnet explorer:

https://testnet-explorer.rayls.com/

# General Limitations

Enygma Public is currently a testnet pilot and uses test tokens with no monetary value. The test demonstrates how shielded payments work on the Rayls Public Chain, but it does not establish production readiness or regulatory approval.

Payments are shielded from the public but remain readable by the designated auditor. On the current testnet deployment, Rayls is the auditor. The auditor can read payment information but cannot spend or move users’ funds.

Some transaction information remains public. Registration, shielding, and unshielding can reveal addresses, tokens, and amounts. A shielded payment also exposes certain metadata, including the relayer, gas fee, nullifiers, and encrypted commitments.

The post-quantum encryption keeps the payment notes and escrowed view keys private against the quantum-computing threat addressed by ML-KEM-768. However, the zero-knowledge proofs, passkeys, and signatures are not post-quantum. The system should therefore be described as quantum-private, not fully quantum-resistant.

As with other privacy systems, immutable ledgers and transaction metadata can also create regulatory and data-protection considerations, including those associated with GDPR.

# Sources:

https://docs.rayls.com/docs/enygma-public

https://docs.rayls.com/docs/enygma-public-who-sees-what

https://docs.rayls.com/docs/how-enygma-public-works

# Conclusion

Canton Network, Hyperledger Fabric, Hyperledger Besu, and Rayls each offer different approaches to privacy and compliance for financial institutions. Canton provides sub-transaction privacy and global composability. Fabric uses channels and private data collections. Besu provides EVM-compatible permissioned networks, with transaction privacy requiring additional design.

Rayls combines its Sovereign infrastructure with the Enygma privacy protocol. Enygma Sovereign is designed for institutional privacy, while Enygma Public brings shielded payments to the Rayls Public Chain. Its model allows payments to be shielded from the public while remaining readable by a designated auditor.

The testnet transactions examined in this research demonstrate the difference in public visibility between a shielded payment and a normal public transfer. In the shielded transaction, the payment amount and recipient were not visible in the public transaction details inspected. In the public transaction, the amount and participating addresses were visible.

This makes Rayls a relevant approach for institutions exploring privacy on public blockchains while retaining an audit path. However, Enygma Public remains a testnet pilot, and its current capabilities should be evaluated within that limitation.
