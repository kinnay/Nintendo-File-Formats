## [LMS](../../formats.md#lms) > [Overview](overview.md) > Flow Chart (MSBF)

This file is identified by the magic number `MsgFlwBn`. The format holds flowcharts.

This page describes file format version 3.

| Type | Description |
| --- | --- |
| `FLW3` | [Nodes](#flw3-block) |
| `FEN1` | [Flowchart Labels](#fen1-block) |
| `REF1` | ? |

## FLW3 Block
This section stores a global pool of all [nodes](#nodes) in the file.

| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 2  | Node count |
| 0x2 | 2  | Branch table index count |
| 0x4 | 12 | Padding |
| 0x10 | 16 per node | [Nodes](#nodes)
| | 2 per ID | [Branch table](#branch-table) |
| | | [String table](#string-table)

### Nodes
Actions defined within the FLW3 Section are done via nodes. 

| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 1 | [Node type](#node-types) |
| 0x1 | 1 |  [Parameter types](#parameter-types) (Only for [Branch Nodes](#branch-node) and [Event Nodes](#event-node))|
| 0x2 | 2 | Reserved |
| 0x4 | 4 | Parameter data |
| 0x8 | 8 | Node data |

#### Node Types
| Value | Type | Description |
| --- | --- | --- |
| 1 | [Message](#message-node) | Prompts a message from an [MSBT](msbt.md) file |
| 2 | [Branch](#branch-node) | Branches to a different node depending on a specific condition |
| 3 | [Event](#event-node) | Executes a specific action or game event | 
| 4 | [Entry](#entry-node) | Node that acts as a starting point for a flowchart |
| 5 | [Jump](#jump-node) | Jumps to a node in the current file or an external MSBF |

#### Parameter Types
The parameter type determines how the 4 byte parameter data will be parsed by the game. Once the data has been interpreted, the values obtained are passed to the node as arguments. 

| Value | Arguments |
| --- | --- |
| 0 | `u32` |
| 1 | `u16`, `u16` | 
| 2 | `u16`, `u8`, `u8` | 
| 3 | `u8`, `u8`, `u16` | 
| 4 | `u8`, `u8`, `u8`, `u8` | 
| 5 | `str` (offset from start of block to string in [string table](#string-table)) |
| 6 | `enum` (index into a set list of items defined by the game) | 

### Message Node
| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 2 | Next node index |
| 0x2 | 2 | [MSBT](msbt.md) file index |
| 0x4 | 2 | Message index into [TXT2](msbt.md#txt2-block) |
| 0x6 | 2 | Unused |

The MSBT file index refers to a file in the [CTI1](msbp.md#cti1-block) block of an [MSBP](msbp.md) fiile or a game-specific mapping. 

### Branch Node 
| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 2 | `0xFFFF`|
| 0x2 | 2 | Condition identifier |
| 0x4 | 2 | Branch table case count |
| 0x6 | 2 | Starting index into the branch table |

### Event Node
| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 2 | Next node index |
| 0x2 | 2 | Event identifier |
| 0x4 | 4 | Unused |

The node identifier allows a game to link the node to a specific action or condition. Duplicate identifiers can exist, it is up to the game to determine how these route to their own functionality. 

### Entry Node
| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 2 | Next node index |
| 0x2 | 6 | Unused |

### Jump Node
| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 2 | Next node index |
| 0x2 | 2 | MSBF file index (`0xFFFF` for current file) |
| 0x4 | 4 | Unused |

The MSBF file index refers to a file in the [CTI1](msbp.md#cti1-block) block of an [MSBP](msbp.md) file or a game-specific mapping. 

The next node index when marked as `0xFFFF` is the end of a flowchart unless it is a branch node.

### Branch Table
Nodes that are branch will jump to a specific case based on a condition. These function like switch statements.

| Offset | Size | Description |
| --- | --- | --- |
| 0x0 || List of node indices |

### String Table 
| Offset | Size | Description |
| --- | --- | --- |
| 0x0 || List of null-terminated strings | 

## FEN1 Block
This block contains the flowchart [labels](overview.md#hash-tables). The index of a flowchart is the location of its Entry [node](#nodes).
