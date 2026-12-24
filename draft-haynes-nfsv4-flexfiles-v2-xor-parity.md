---
title: XOR Parity Encoding for the Flexible File Version 2 Layout Type
abbrev: XOR Parity Encoding
docname: draft-haynes-nfsv4-flexfiles-v2-xor-parity-latest
category: std
date: {DATE}
consensus: false
ipr: trust200902
area: Web and Internet Transport
workgroup: Network File System Version 4
keyword: Internet-Draft
stand_alone: true
pi:
- toc
- sortrefs
- symrefs
- docmapping
- comments
venue:
  group: Network File System Version 4
  type: Working Group
  mail: nfsv4@ietf.org
  arch: https://mailarchive.ietf.org/arch/browse/nfsv4/
  github: loghyr/flexfiles-v2-xor-parity
author:
- ins: T. Haynes
  name: Thomas Haynes
  email: loghyr@gmail.com
  org: Hammerspace
normative:
  I-D.haynes-nfsv4-flexfiles-v2:
    title: Parallel NFS (pNFS) Flexible File Layout Version 2
    author:
    - ins: T. Haynes
      name: Thomas Haynes
    seriesinfo:
      Internet-Draft: draft-haynes-nfsv4-flexfiles-v2-10
    date: '2026-12-24'
    target: https://datatracker.ietf.org/doc/html/draft-haynes-nfsv4-flexfiles-v2-10
    display: BASE
  I-D.haynes-nfsv4-flexfiles-v2-chunks:
    title: Chunk Substrate and Operations for the Flexible File Version 2 Layout
      Type
    author:
    - ins: T. Haynes
      name: Thomas Haynes
    seriesinfo:
      Internet-Draft: draft-haynes-nfsv4-flexfiles-v2-chunks-00
    date: '2026-12-24'
    target: https://datatracker.ietf.org/doc/html/draft-haynes-nfsv4-flexfiles-v2-chunks-00
    display: CHUNKS
  I-D.haynes-nfsv4-flexfiles-v2-encoding-registry:
    title: Encoding Framework and Registry for the Flexible File Version 2 Layout
      Type
    author:
    - ins: T. Haynes
      name: Thomas Haynes
    seriesinfo:
      Internet-Draft: draft-haynes-nfsv4-flexfiles-v2-encoding-registry-00
    date: '2026-12-24'
    target: https://datatracker.ietf.org/doc/html/draft-haynes-nfsv4-flexfiles-v2-encoding-registry-00
    display: ENCODINGS
  I-D.haynes-nfsv4-flexfiles-v2-rs-vandermonde:
    title: Reed-Solomon Vandermonde Encoding for the Flexible File Version 2
      Layout Type
    author:
    - ins: T. Haynes
      name: Thomas Haynes
    seriesinfo:
      Internet-Draft: draft-haynes-nfsv4-flexfiles-v2-rs-vandermonde-00
    date: '2026-12-24'
    target: https://datatracker.ietf.org/doc/html/draft-haynes-nfsv4-flexfiles-v2-rs-vandermonde-00
    display: RS
informative:
  I-D.haynes-nfsv4-flexfiles-v2-requirements:
    title: Requirements and Rationale for the Flexible File Version 2 Layout
      Type
    author:
    - ins: T. Haynes
      name: Thomas Haynes
    seriesinfo:
      Internet-Draft: draft-haynes-nfsv4-flexfiles-v2-requirements-00
    date: '2026-12-24'
    target: https://datatracker.ietf.org/doc/html/draft-haynes-nfsv4-flexfiles-v2-requirements-00
    display: REQUIREMENTS
submissiontype: IETF

--- abstract

This document specifies the exclusive OR (XOR) parity encoding for the Flexible File Version 2 Layout Type.
It is part of a family of specifications extending Parallel NFS
(pNFS), which separates metadata management from data access.

--- note_Note_to_Readers

This is an individual submission and does not reflect Working Group
consensus. Source and discussion information appear above.

--- middle

# Introduction

Parallel NFS (pNFS) separates file metadata management from data
access on storage devices. This document specifies the exclusive OR (XOR) parity encoding for the Flexible File Version 2 Layout Type.

The layout and chunk protocol are specified in
{{I-D.haynes-nfsv4-flexfiles-v2}} and
{{I-D.haynes-nfsv4-flexfiles-v2-chunks}}.

The encoding framework and registry are specified in
{{I-D.haynes-nfsv4-flexfiles-v2-encoding-registry}}.

In this document, k is the number of data shards and m is the
number of parity shards in an encoded stripe.

# Requirements Language

{::boilerplate bcp14-tagged}

# FFV2_ENCODING_XOR_PARITY {#sec-encoding-xor-parity}

## Overview

FFV2_ENCODING_XOR_PARITY is a single-parity, systematic,
RAID-5-shape encoding: k data shards accompanied by one parity
shard computed as the bytewise XOR of every data shard.
Parameters: k in the range 1 to 254, m fixed at 1.

Unlike Reed-Solomon and Linux md/raid6, XOR_PARITY requires no
finite-field arithmetic.  The "encoding" is a plain XOR
reduction across k shards, so the implementation footprint is
trivial and the compute cost scales at memory bandwidth.  This
makes XOR_PARITY the simplest candidate encoding: any
conformant implementation can support it without a GF(2^8)
library.

## Encoding

Given k data shards, each of shard_len bytes, encoding produces
a single parity shard of shard_len bytes:

~~~
For each byte position j in [0, shard_len):
  parity[j] = data[0][j] XOR data[1][j] XOR ... XOR data[k-1][j]
~~~

All shards (data and parity) are the same size.  No table
lookups, no multiplications; a straight bitwise XOR reduction.

## Recovery

XOR_PARITY tolerates the loss of exactly one shard (any one
data shard or the parity shard).

- Missing data shard `data[i]`: reconstruct by XOR-ing all
  surviving shards (k-1 data shards plus the parity shard):
  `data[i][j] = parity[j] XOR data[0][j] XOR ... (skip i) ... XOR data[k-1][j]`.
- Missing parity shard: recompute from the k intact data
  shards using the encoding step above.

Reconstruction cost is a single XOR reduction over shard_len
bytes; memory bandwidth dominates.  No matrix inversion is
required.

Loss of two or more shards is unrecoverable under XOR_PARITY.
Deployments requiring tolerance of two or more concurrent
losses SHOULD use FFV2_ENCODING_LINUX_MD_RAID (m=2) or
FFV2_ENCODING_RS_VANDERMONDE (configurable m).

## Interoperability

XOR_PARITY produces a parity shard byte-identical to the P
(first) parity row of Reed-Solomon Vandermonde encoding at m=1
and to the P row of Linux md/raid6, whose m is fixed at 2.
This follows from using the same primitive coefficients:

- RS Vandermonde at m=1 uses parity row `[1, 1, ..., 1]` in
  GF(2^8), which reduces to bitwise XOR (see
  {{Section 3 of I-D.haynes-nfsv4-flexfiles-v2-rs-vandermonde}}).
- LINUX_MD_RAID's P row is defined as the bitwise XOR of every
  data shard, identical to XOR_PARITY's parity by
  construction.

A receiver capable of FFV2_ENCODING_RS_VANDERMONDE at m=1 or
FFV2_ENCODING_LINUX_MD_RAID therefore consumes an
XOR_PARITY-encoded chunk without re-encoding, provided the k
matches.  Conversely, an XOR_PARITY receiver consumes the P
row of any GF(2^8) family encoding at m >= 1 unchanged.

## XOR_PARITY Interoperability Test Vectors

Concrete byte-level test vector with `k = 3`, `m = 1`,
`shard_len = 1`:

| `data[0]` | `data[1]` | `data[2]` | parity | Notes |
|---|---|---|---|---|
| `0x00`  | `0x00`  | `0x00`  | `0x00` | zero input                    |
| `0x01`  | `0x00`  | `0x00`  | `0x01` | single non-zero data shard    |
| `0x01`  | `0x02`  | `0x04`  | `0x07` | 0x01 XOR 0x02 XOR 0x04 = 0x07 |
| `0x37`  | `0x91`  | `0xac`  | `0x0a` | matches P from {{Section 3.7.2 of I-D.haynes-nfsv4-flexfiles-v2-rs-vandermonde}} |
| `0xff`  | `0xff`  | `0x00`  | `0x00` | 0xff XOR 0xff XOR 0x00 = 0x00 |
{: #tbl-xor-parity-test-vector title="XOR_PARITY test vector: k=3, m=1"}

The fourth row is byte-identical to the P entry of the same
input in {{Section 3.7.2 of I-D.haynes-nfsv4-flexfiles-v2-rs-vandermonde}} -- the wire-compat
property in action.

## XOR_PARITY Shard Sizes

All XOR_PARITY shards (data and parity) are exactly shard_len
bytes.  chunk_size equals shard_len for every mirror in the
layout.  Total storage overhead is `1/k` of payload.

| Configuration | File Size | Shard Size | Total Storage | Overhead |
|---|---|---|---|---|
| 3+1 | 3 KB | 1 KB   | 4 KB    | 33% |
| 3+1 | 1 MB | ~342 KB | ~1.33 MB | 33% |
| 7+1 | 7 KB | 1 KB   | 8 KB    | 14% |
| 7+1 | 1 MB | ~147 KB | ~1.14 MB | 14% |
{: #tbl-xor-parity-shards title="XOR_PARITY shard sizes for common configurations"}

# Security Considerations

An encoding provides redundancy against data loss. It does not
authenticate a writer or establish the integrity of reconstructed
data. The chunk checksum, authorization, and repair validation
requirements in {{I-D.haynes-nfsv4-flexfiles-v2-chunks}} and
{{I-D.haynes-nfsv4-flexfiles-v2}} apply to each encoding defined here.
An implementation validates the layout's geometry and bounds
before allocating buffers or processing encoded data.

# IANA Considerations

This document supplies the encoding specification for values
6 (FFV2_ENCODING_XOR_PARITY)
in the registry established by
{{I-D.haynes-nfsv4-flexfiles-v2-encoding-registry}}. The registry
document contains the initial assignment table.

--- back

# Acknowledgments
{:numbered="false"}

The contributors to the original flexible file v2 layout draft
made these specifications possible. The full acknowledgments
appear in {{I-D.haynes-nfsv4-flexfiles-v2-requirements}}.
