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

### Distributed Key Generation (DKG)

### Signature Aggregator



<div align="center" id="DKG">
    <img src="images/PyFrost-DKG-dark.svg" alt="PyFrost DKG">
    <p><i><strong>Figure 2</strong> shows the procedure to generate a distributed key.</i><p>
</div>

<div align="center" id="Nonces">
    <img src="images/PyFrost-Nonces-dark.svg" alt="PyFrost Nonces">
    <p><i><strong>Figure 3</strong> indicates nonce(s) exchange between Nodes and SA.</i><p>
</div>

<div align="center" id="Sign">
    <img src="images/PyFrost-Sign-dark.svg" alt="PyFrost Sign">
    <p><i><strong>Figure 4</strong> depicts how a signature issue in PyFrost.</i><p>
</div>