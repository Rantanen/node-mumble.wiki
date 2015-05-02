A channel on amumble server.

## Index

 * Methods
   * [Channel.sendMessage(message)](#channelsendmessagemessage)
 * Attributes
   * [Channel.links](#channellinks)
   * [Channel.children](#channelchildren)
   * [Channel.users](#channelusers)
 * Events
   * [Event: rename](#event-rename)
   * [Event: links-add](#event-links-add)
   * [Event: links-remove](#event-links-remove)
   * [Event: move](#event-move)
   * [Event: remove](#event-remove)

## Methods

### Channel.sendMessage(message)

Will send a message to this channel.

#### Parameters
 * **message**: The message to send to this channel.

## Attributes

### Channel.links

An array containing all channels that are linked to this channel.

### Channel.children

An array containing all sub-channels of this channel.

### Channel.users

An array containing all users connected to this channel.

## Events

### Event: rename

``` function(oldName, newName) { ... }```

Fired when the channels name was changed.

#### Parameters
 * **oldName**: The channels former name.
 * **newName**: The new name of this channel.

### Event: links-add

```function(links) { ... }```

Fired, when new links were added to this channel.

#### Parameters
 * **links**: An array containing all new links.

### Event: links-remove

```function(links) { ... }```

Fired, when links were removed from this channel.

#### Parameters
 * **links**: An array containing all links that were removed.

### Event: move

```function(oldParent, newParent) { ... }```

When this channel gets moved, this event will be fired.

#### Parameters
 * **oldParent**: The old parent of this channel.
 * **newParent**: The new parent of this channel (The channel it was moved into).

### Event: remove

```function() { ... }```

When this channel was removed, this event will be fired.