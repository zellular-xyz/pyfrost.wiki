# PyFrost

PyFrost is a Python-based implementation of the [FROST (Flexible Round-Optimized Schnorr Threshold Signatures) protocol](https://eprint.iacr.org/2020/852.pdf). This protocol stands out in the field of threshold signature protocols due to its efficient approach that allows signing in a single round. PyFrost follows the standard FROST protocol for these single-round signing operations.

In addition, PyFrost integrates features from the [Identifiable Cheating Entity FROST Signature Protocol](https://eprint.iacr.org/2021/1658.pdf) within its *distributed key generation (DKG)* framework. This enhancement helps identify and address malicious activities. For instance, it can detect scenarios where dishonest participants might selectively share secrets during the DKG process, aiming to unfairly exclude honest participants.

For those new to these concepts, [this tutorial](https://github.com/SAYaghoubnejad/pyfrost/wiki/PyFrost-TSS-Protocol) offers a beginner-friendly introduction. It covers essential cryptographic concepts integral to PyFrost, such as Threshold Signatures, Distributed Key Generation, Cheating Identification, Standard Schnorr Signatures, and Single-Round Schnorr Threshold Signatures.

The PyFrost package not only implements the cryptographic functionalities of the FROST protocol but also includes a networking package. This package features libp2p clients, which are essential for nodes, signature aggregators, and distributed key generators, facilitating and secure network communications.

## Frost Implementation

We have implemented the FROST algorithm based on the [Identifiable Cheating Entity FROST Signature Protocol](https://eprint.iacr.org/2021/1658.pdf). This implementation assigns a unique set of private-public keys to each node per DKG. It uses the private key of the $i$th node and the public key of the $j$th node to secure data exchange between nodes $i$ and $j$. The data exchange, including the broadcast of `round1` data and the secret sharing in `round2`, is facilitated through a broadcast channel (i.e., *DKG Initiator* found in `pyfrost/network/dkg.py`). In the event of dishonesty, a complaining node can reveal its private key. This enables decryption and verification of the message sent to the complainant to ascertain the accused node's guilt or innocence.

The cryptographic functions of this implementation are summarized as follows:
1. `pyfrost.KeyGen.round1()`: Initiates key generation.
2. `pyfrost.KeyGen.round2()`: Processes data from the first round and prepares data to exchange between each set of nodes.
3. `pyfrost.KeyGen.round3()`: Finalizes key generation and handles complaints.
4. `pyfrost.Key.sign()`: Generates a partial signature.
5. `pyfrost.create_nonces()`: Creates nonces for signature issuance.
6. `pyfrost.aggregate_nonce()`: Aggregates nonces for signature verification.
7. `pyfrost.aggregate_signatures()`: Combines individual signatures into a single, verifiable signature.
8. `pyfrost.verify_single_signature()`: Verifies each node's signature share.
9. `pyfrost.verify_group_signature()`: Validates the aggregated group signature.

Detailed information about each function, including their input and output formats, can be found in the [PyFrost Documentation](https://github.com/SAYaghoubnejad/pyfrost/wiki/PyFrost-Documentation).

## Network

As illustrated in [Figure 1](#Components), our PyFrost implementation utilizes [py-libp2p](https://github.com/libp2p/py-libp2p) as the foundational network protocol for *multi-party communication (MPC)*. This is crucial for both Distributed Key Generation (DKG) and signature issuance processes. In our network architecture, the nodes act as servers. They await instructions from either the *DKG initiator* or the *Signature aggregator (SA)*. These nodes execute the appropriate functions (handlers) upon receiving calls from the DKG initiator or SA. In this setup, the DKG initiator and SA take on the client roles within our system.

<div align="center" id="Components">
    <img src="images/PyFrost-System-dark.svg" alt="PyFrost System Components">
    <p><i><strong>Figure 1:</strong> This figure depicts the different components of the PyFrost network and their interconnections.</i></p>
</div>

### Node

Nodes in the PyFrost network are the fundamental units participating in the Multi-Party Communication (MPC) process. Each Node essentially functions as a `py-libp2p` server, receiving incoming requests (e.g., `round1` of DKG or `sign`), processing these requests, and invoking corresponding functions in PyFrost to fulfill them. Nodes are also responsible for maintaining data (utilizing a database if necessary) and authorizing the caller of a request while verifying its permissions. Additionally, Nodes offer a feature that allows developers to validate data to be signed, using a decorator. For more information, read `/home/say/Project/Muon/pyfrost/pyfrost/network/examples/abstracts.py`.

### Distributed Key Generation (DKG) Initiator

The Distributed Key Generation (DKG) Initiator is a `py-libp2p` client responsible for initiating the DKG process and maintaining the generated key upon receiving a response. Specifically, the DKG Initiator invokes `round1` on Nodes selected from a group of $n$ Nodes designated as participants in the DKG process and receives the data that should be broadcasted to all Nodes in the party along with a request for `round2` initiation. Upon the completion of `round2`, the DKG initiator receives encrypted data from every Node that should be unpacked, aggregated, and sent to its corresponding Nodes upon calling for `round3`; after which the DKG completes (if no complaints are raised), and the DKG Initiator receives the distributed key and the public share of each Node.

<div align="center" id="DKG">
    <img src="images/PyFrost-DKG-dark.svg" alt="PyFrost DKG">
    <p><i><strong>Figure 2</strong> shows the procedure to generate a distributed key.</i><p>
</div>

### Signature Aggregator (SA)

The Signature Aggregator (SA), similarly, is a `py-libp2p` client that requests the issuance of signatures. To do so, as depicted in [Figure 3](#Nonces), a random nonce should be established between each Node and SA (the concept of this nonce is elaborated in detail in [PyFrost TSS protocol documentation](https://github.com/SAYaghoubnejad/pyfrost/wiki/PyFrost-TSS-Protocol#flexible-round-optimised-threshold-schnorr-signature-frost)). To establish these nonces, the SA first creates a call request indicating the size of the batch of nonces it wants and sends it to the Node. The Node then generates a batch of random numbers, each of which is a set of public-private keys, stores them, and sends the public keys as a response to the SA.

To issue a signature, the SA again creates a call and sends it to the Nodes, accompanied by a list of nonces, each containing a public nonce generated by the respective Nodes. Then each Node validates the data to be signed, retrieves its share from the distributed key and its private part of nonce it generated, signs the data, nonce and others nonces with its share, and sends the signed data along with the signature to the SA to be aggregated with other signatures. This process is shown in [Figure 4](#Sign).

<div align="center" id="Nonces">
    <img src="images/PyFrost-Nonces-dark.svg" alt="PyFrost Nonces">
    <p><i><strong>Figure 3</strong> indicates nonce(s) exchange between Nodes and SA.</i><p>
</div>

<div align="center" id="Sign">
    <img src="images/PyFrost-Sign-dark.svg" alt="PyFrost Sign">
    <p><i><strong>Figure 4</strong> depicts how a signature is issued in PyFrost.</i><p>
</div>