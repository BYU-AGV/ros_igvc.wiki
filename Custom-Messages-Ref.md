Messages are how data is sent between nodes. If you want to publish or subscribe to a custom data format, you will need to create a custom message. This page is a reference to show the data structure and names for all custom messages we create. I have made an example message called `coord`; I will demonstrate the structure of this page below. If you create a new message, just match the format and document it here.

A reference for the .msg format can be found [here](http://wiki.ros.org/msg).

### coord.msg
|Data Type|Name|
|---------|----|
|int32    | x  |
|int32    | y  |
|int32    | z  |