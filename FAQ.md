Frequently Asked questions:

- [What types of shard keys are supported by the `ShardChunkMongoSplitter`?](#what-types-of-shard-keys-are-supported-by-the-shardchunkmongosplitter)

### What types of shard keys are supported by the `ShardChunkMongoSplitter`?

The `ShardChunkMongoSplitter` does **not** support a hashed `_id` index, since MongoDB will instead use the unhashed `_id` index to create the splits, resulting in all data on one split. All other index types are supported, including hashed indexes on fields that are not `_id`.