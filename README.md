# Sharelist — List Sharing App

Server and client (native and web) for sharing lists of things.

Uses CRDTs to merge simultaneous changes.

![Screenshot](/screenshot.png?raw=true)

## Testing Locally

Run the server: `zig build serve-native`

Run the native client: `zig build run`

### Testing Web Client

Run the server: `zig build serve`

Browser open `http:localhost:3000/sharelist/?id=abcdef00abcdef00`

## Add New List

`zig build make-list` will generate a random list and output example urls.

Or create an empty file with an 16 char lowercase hex name in lists: `touch lists/abcdef01abcdef01`

## Deploying

Compile server and web:
`zig build compile-server -Doptimize=safe`
`zig build web -Doptimize=small`

Copy files:
```
cd zig-out/bin
scp server index.html web.js web.wasm <your server>
```

Run server:
`./server index.html web.js web.wasm`

Here is a systemd service file (put in /etc/systemd/system/sharelist.service):
```
[Unit]
Description=Sharelist
After=network.target

[Service]
Type=simple
User=sharelist
WorkingDirectory=/home/sharelist
ExecStart=/home/sharelist/server index.html web.js web.wasm
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

## CRDT Details

Sharelist uses "State-based" CRDT (Conflict-free Replicated Data Type).  During a sync the entire list is transmitted, and the hard part is how to merge two lists together.

Each item in the list has a globally unique id that never changes, plus a timestamp when it was last modified.  When merging lists, the most-recent version of each item wins (Last-Write-Wins).

There are a few interesting cases:

### Reordering Items

Each item has an `order` f64 field. The start of the list is 0, the end is 1, and all `order` fields are between.

We could overwrite the `order` field of all list items on a reorder action.

While this technically meets the CRDT criteria (each user would see the same merged list), it violates the user's expectation:
* Bob changes status of element B
* Alice reorders element A (this also updates element B)
* When merged, Bob's change is "lost", because Alice's update is later and wins

The expectation is that reordering one element should not update other elements.  We want to keep the reorder "local".

We could have a separate timestamp for each field, so that changing the `order` field only impacts other `order` fields.  That is better but gives:
* Bob reorders element B
* Alice reorders element A (this also updates element B)
* When merged, Bob's reorder is "lost", because Alice's update is later and wins

What Sharelist does is only change the `order` field of the item being reordered.  It is set to the average of the two items it's being inserted between.

### Running Out of Precision

After many reorders, it's possible that two items have close enough floating point `order` that we can't insert an item between.

In that rare case we update the `order` for all items in the list.  This should be very rare, and gets the list back into a healthy state.

### Adding New Items

The simple way to add an item is to average last item's `order` and 1.  But that runs out of precision relatively quickly.

Instead we add 1e-6 to the last item's `order` (if there is at least that much room left before we hit 1).

### Deleting Old Items

When merging lists, any item that is only in one list is included in the merge (assumed that it is new).  We follow the classic CRDT strategy of "tombstones".  Deleted items are left in the list but `status` is marked as `.history`.

For Sharelist these are still usefully included in the search dropdown, so they can be reused.

But for very old items (currently over a year without update), the merge operation drops them.  This helps keep lists from growing forever.
