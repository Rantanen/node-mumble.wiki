This class represents a single user on a server.

## Index

 * Methods
   * [User.outputStream()](#useroutputstream)
   * [User.canTalk()](#usercantalk)
   * [User.canHear()](#usercanhear)
   * [User.sendMessage(message)](#usersendmessagemessage)
 * Attributes
   * [User.session](#usersession)
   * [User.name](#username)
   * [User.id](#userid)
   * [User.mute](#usermute)
   * [User.deaf](#userdeaf)
   * [User.suppress](#usersuppress)
   * [User.selfMute](#userselfmute)
   * [User.selfDeaf](#userselfdeaf)
   * [User.hash](#userhash)
   * [User.recording](#userrecording)
   * [User.prioritySpeaker](#userpriorityspeaker)
   * [User.channel](#userchannel)
 * Events
   * [Event: move](#event-move)
   * [Event: mute](#event-mute)
   * [Event: self-mute](#event-self-mute)
   * [Event: self-deaf](#event-self-deaf)
   * [Event: suppress](#event-suppress)
   * [Event: recording](#event-recording)
   * [Event: priority-speaker](#event-priority-speaker)
   * [Event: disconnect](#event-disconnect)

## Methods

### User.outputStream()

Will return an outputStream which only delivers audio sent by this specific user.

### User.canTalk()

Will return true when the user is neither *mute*, *selfMute* nor *suppress*.

### User.canHear()

Will return true when the user is not *selfDeaf* nor *deaf*.

### User.sendMessage(message)

Will send a text-message to this user.

#### Parameters
 * **message**: The text to send to the user.

## Attributes

### User.session

The session id of this user.

### User.name

The username of this user.

### User.id

This users unique id.

### User.mute

*true* when the user was muted on the server, *false* otherwise.

### User.deaf

*true* when the user was deafened on the server, *false* otherwise.

### User.suppress

*true* when the user was suppressed on the server, *false* otherwise.

### User.selfMute

*true* when the user was muted him-/herself, *false* otherwise.

### User.selfDeaf

*true* when the user deafened him-/herself, *false* otherwise.

### User.hash

The unique has for this user.

### User.recording

*true* when the user is currently recording, *false* otherwise.

### User.prioritySpeaker

*true* when the user is a priority speaker, *false* otherwise.

### User.channel

The [channel](Channel-Class) the user is currently in.

## Events

### Event: move

```function(oldChannel, newChannel) { ... }```

Fired once this user moved from one channel to another.

#### Parameters
 * **oldChannel**: Channel the user left.
 * **newChannel**: Channel the user entered.

### Event: mute

```function(muted) { ... }```

Fired once this user was muted or unmuted.

#### Parameters
 * **muted**: *true* if the user is now muted and *false* otherwise.

### Event: self-mute

```function(muted) { ... }```

Fired whenever this user muted or unmuted him-/herself.

#### Parameters
 * **muted**: *true* if the user is now muted and *false* otherwise.

### Event: self-deaf

```function(deaf) { ... }```

Fired whenever this user deafened or undeafened him-/herself.

#### Parameters
 * **muted**: *true* if the user is now deafened and *false* otherwise.

### Event: suppress

```function(suppressed) { ... }```

This event will be cast whenever this user was suppressed or unsuppressed.

#### Parameters
 * **suppressed**: *true* if the user is now suppressed and *false* otherwise.

### Event: recording

```function(recording) { ... }```

Fired whenever this user started or stopped recording.

#### Parameters
 * **recording**: *true* if the user is now recording and *false* otherwise.

### Event: priority-speaker

```function(priority) { ... }```

When this user gains or loses priority-speaker status.

#### Parameters
 * **priority**: *true* if the user is now priority speaker and *false* otherwise.
### Event: disconnect

```function() { ... }```

This event is fired when this user has disconnected.