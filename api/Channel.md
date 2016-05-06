<a name="Channel"></a>

## Channel()

Single channel on the server.


* [Channel()](#user-content-Channel)
  * _Methods_
    * [addSubChannel(name)](#user-content-Channel+addSubChannel)
    * [getPermissions(callback)](#user-content-Channel+getPermissions)
    * [join()](#user-content-Channel+join)
    * [remove()](#user-content-Channel+remove)
    * [sendMessage(message)](#user-content-Channel+sendMessage)
  * _Properties_
    * [children](#user-content-Channel+children)
    * [links](#user-content-Channel+links)
    * [users](#user-content-Channel+users)
    * [id](#user-content-Channel+id)
    * [name](#user-content-Channel+name)
  * _Events_
    * ['links-add' (newChannels)](#user-content-Channel+event_links-add)
    * ['links-remove' (linksRemove)](#user-content-Channel+event_links-remove)
    * ['move' (oldParent, newParent)](#user-content-Channel+event_move)
    * ['permissions-update' (permissions)](#user-content-Channel+event_permissions-update)
    * ['remove'](#user-content-Channel+event_remove)

<a name="Channel+addSubChannel"></a>

### channel.addSubChannel(name)
Adds a sub-channel to the current channel.  

**Params**

- name <code>String</code> - New sub-channel name.


<a name="Channel+getPermissions"></a>

### channel.getPermissions(callback)
Retrieves the channel permissions  

**Params**

- callback <code>function</code> - Result callback


<a name="Channel+join"></a>

### channel.join()
Join the channel  


<a name="Channel+remove"></a>

### channel.remove()
Removes the current channel.  


<a name="Channel+sendMessage"></a>

### channel.sendMessage(message)
Sends a message to the channel.  

**Params**

- message <code>String</code> - The message to send.


<a name="Channel+children"></a>

### channel.children
Child channels  


<a name="Channel+links"></a>

### channel.links
Linked channels  


<a name="Channel+users"></a>

### channel.users
Users in the channel  


<a name="Channel+id"></a>

### channel.id
Unique id of the channel.  


<a name="Channel+name"></a>

### channel.name
The name of the channel.   


<a name="Channel+event_links-add"></a>

### Event: 'links-add'
Emitted when this channel is linked to new ones.  

**Params**

- newChannels <code>[Array.&lt;Channel&gt;](#Channel)</code> - The newly linked channels.


Also available through the client `channel-links-add` event.

<a name="Channel+event_links-remove"></a>

### Event: 'links-remove'
Emitted when channel links are removed.  

**Params**

- linksRemove <code>[Array.&lt;Channel&gt;](#Channel)</code> - The removed channels.


Also available through the client `channel-links-remove` event.

<a name="Channel+event_move"></a>

### Event: 'move'
Emitted when the channel is moved in the channel hierarchy.  

**Params**

- oldParent <code>[Channel](#Channel)</code> - Old parent channel.
- newParent <code>[Channel](#Channel)</code> - New parent channel.


Also available through the client `channel-move` event.

<a name="Channel+event_permissions-update"></a>

### Event: 'permissions-update'
Emitted when the channel permissions are updated.  

**Params**

- permissions <code>Permissions</code> - The new permissions


Also available through the client `channel-permissions-update` event.

<a name="Channel+event_remove"></a>

### Event: 'remove'
Emitted when the channel is removed from the channel tree.  

**Descripion**: Also available through the client `channel-remove` event.  

