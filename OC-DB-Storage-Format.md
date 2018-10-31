# What is OC-DB?
OC-DB is a simple key-value database designed for the EEPROM chips on OC units. It was designed to allow for a simple yet flexible storage mechanism to allow us to store board IDs, the system ID, and (eventually) inventory info with pin mappings and device addresses. The format was designed to be a primarily constant storage mechanism, but with the ability to add new entries with minimal impact on the existing data.

# EEPROM Layout
The database is broken into 2 main sections: the entry table and payload blob. The top of the layout is an index based lookup table that contains pointers for each entry in the database. After the table, the entries are simply inserted one after another. Ordering of the payloads can be arbitrary if required. The size of table allocated is adjustable, but the current OC boards are flashed with 20 entry tables for future-proofing.

**Note**: reserved/unused bytes are set to `0xFF`

Size | Description
---|---
12B  | Table Header
400B | Table Entries (un-ordered)
8B   | Table Footer
XB   | Payload

## Entry Table
### Header (12B)
Size | Description
---|---
2B | Magic Word `0x0CDB`
2B | DB Version `0x0001`
1B | TBL Size 1B (total reserved table entries)
1B | TBL Len (# entries)
1B | TBL Type (user defined)
4B | Reserved

### Entries (20B * TBL Size)
Size | Description
---|---
2B | Entry ID
2B | Payload offset (absolute pointer to payload)
2B | Payload Len
2B | Payload version (user defined version info)
4B | Payload CRC (crc32 of payload data)
8B | Reserved

### Footer (8B)
Size | Description
---|---
4B | Table CRC
4B | Reserved

## Payload
Size | Description
---|---
XB | Entry1
8B | Reserved
XB | Entry2
8B | Reserved
...
XB | EntryN
8B | Reserved

### Reading table entries
To look up an entry in the table, the software first performs a sequential search over the entries to find the ID of the entry it wishes to read. Once the entry has been located, the software can simply look up the payload by reading from the `offset` location in EEPROM for `Payload len` bytes. The software may optionally verify the CRC of the payload for data security.

As entries are referenced by a 2B index, the table header includes a 'Table Type' variable the users may set in order to designate the type of data stored in the database.