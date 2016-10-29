## Ticker, src/tick.rs
Ticker manages events. Originally started as an event queue which drained every frame, it expanded to carry future events to handle thrown physics & multi frame melee instances

A Tick is a frame ID, subframe ID pair. Ticker stores events in a binary heap which it can be requested to pop all ticks with a the current frame ID. It also stores a hashmap of frame ids to current subframe ids

Currently actions are implemented as boxed functions taking mutable references to RNG & World. I intend to move these specific actions into an enum eventually

## Flood, src/flood.rs
rg uses a scanline floodfill algorithm. It avoids redundant lookback by using 2 stacks: an up stack & a down stack. When a segment finds itself expanding, it queues segments to go in the opposite direction on the expanded portions. This is handled by flipping up/down parameters to the roll method