# PyFrost

PyFrost is a Python-based implementation of the [FROST (Flexible Round-Optimized Schnorr Threshold Signatures) protocol](https://eprint.iacr.org/2020/852.pdf). This protocol stands out in the field of threshold signature protocols due to its efficient approach that allows signing in a single round. PyFrost follows the standard FROST protocol for these single-round signing operations.

In addition, PyFrost integrates features from the [Identifiable Cheating Entity FROST Signature Protocol](https://eprint.iacr.org/2021/1658.pdf) within its *distributed key generation (DKG)* framework. This enhancement helps identify and address malicious activities. For instance, it can detect scenarios where dishonest participants might selectively share secrets during the DKG process, aiming to unfairly exclude honest participants.

For those new to these concepts, [this tutorial](https://github.com/SAYaghoubnejad/pyfrost/wiki/PyFrost-TSS-Protocol) offers a beginner-friendly introduction. It covers essential cryptographic concepts integral to PyFrost, such as Threshold Signatures, Distributed Key Generation, Cheating Identification, Standard Schnorr Signatures, and Single-Round Schnorr Threshold Signatures.

The PyFrost package not only implements the cryptographic functionalities of the FROST protocol but also includes a networking package. This package features libp2p clients, which are essential for nodes, signature aggregators, and distributed key generators, facilitating and secure network communications.

