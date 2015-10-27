# Peer state-transition matrix

## Domain

The following table shows the possible state transitions in regards to peers. Note that the events and states represent the domain and what is meaningful to the user, rather than design-level information. The columns represent (numbered) states, and the rows represent events. The cells show the new state, or a dash if the transition is not allowed. The cells also sometimes link to a note found below the table.

<table>
<tr><th></th><th>1. Unknown</th><th>2. Unassigned (Unlinked)</th><th>3. Trusted (Linked)</th><th>4. Ignored</th></tr>
<tr><td>Peer Discovered</td><td>1 (a)</td><td>-</td><td>-</td><td>-</td></tr>
<tr><td>Peer Assigned</td><td>3 (b)</td><td>3</td><td>-</td><td>3</td></tr>
<tr><td>Peer Ignored</td><td>4</td><td>4</td><td>4</td><td>-</td></tr>
<tr><td>Peer Unignored</td><td>-</td><td>-</td><td>-</td><td>2</td></tr>
<tr><td>Peer Removed</td><td>-</td><td>1 (c)</td><td>1 (c)</td><td>1 (c)</td></tr>
</table>

### Notes

<ol type="a">
<li>A peer can be discovered in several ways, such as through finding the peer in the XMPP roster, an incoming presence subscription, having the peer communicated to the given user in some other way, having the peer added without a contact, etc.</li>
<li>Assigning an <em>Unknown</em> peer is the same as adding a peer and at the same time assigning the peer to a contact.</li>
<li>Removing a peer should, in addition to having the peer being removed from the local roster, probably have as side-effects to cancel any presence subscriptions from the peer as well as removing the peer from the remote roster.</li>
</ol>

### Other remarks

* <em>Unknown</em> means that the system is unaware of the peer.
* <em>Unassigned (Unlinked)</em> means that we have not yet decided whether to trust/link, or ignore, the peer. No information is revealed to the peer while the peer is in this state. The state applies to any peer that we know about for some reason, but has not assigned to a contact or ignore yet. It could be an address received from the XMPP roster, or an address communicated to us in another way.
* <em>Trusted (Linked)</em> means that we show our presence and any other "public" information related to ourselves to this peer (public information could for instance be a desired alias). This is the only state in which we share "public" information with the peer. A peer being in this state will necessarily mean that the peer is assigned to a contact. This is the only state in which Pontarius will send and accept presence subscription requests on the user's behalf.
* <em>Ignored</em> means that the peer should be considered irrelevant for Pontarius. However, incoming presence subscription requests from ignored peers should <em>not</em> be ignored. We should also not cancel outgoing subscription requests, at least not [willy-nillily](http://www.pilkipedia.co.uk/wiki/index.php/Dictionary_of_Karl_Pilkington). Ignored peers should generally not be visible in the user interface (however, we should allow for the possibility of inspecting ignored peers, as well as "unignoring" ignored peers).

## Design: [...]

A more detailed and implementation-specific version of the above follows.

<table>
<tr><th></th><th>1. Unknown</th><th>2. Unlinked</th><th>3. Linked</th><th>4. Ignored</th></tr>
<tr><td>Incoming Peer From XMPP Roster</td><td>2</td><td>2</td><td>3</td><td>4</td></tr>
<tr><td>Incoming Presence Subscription Request</td><td>2</td><td>2</td><td>3 (a)</td><td>4 (b)</td></tr>
<tr><td>Peer Missing From XMPP Roster</td><td>-</td><td>2</td><td>3 (c)</td><td>4</td></tr>
<tr><td>Peer Added (To/With Contact)</td><td>3 (c)</td><td>3 (c)</td><td>-</td><td>3 (c)</td></tr>
<tr><td>Peer Added (Without Contact)</td><td>2</td><td>2</td><td>3 (c)</td><td>4</td></tr>
<tr><td>Peer Ignored</td><td>4</td><td>4</td><td>4</td><td>-</td></tr>
<tr><td>Peer Unignored</td><td>-</td><td>-</td><td>-</td><td>2</td></tr>
<tr><td>Peer Removed</td><td>-</td><td>1 (d)</td><td>1 (d)</td><td>1 (d)</td></tr>
</table>

### Notes

<ol type="a">
<li>Presence subscription requests from linked/trusted peers should be automatically accepted.</li>
<li>Presence subscription requests from ignored peers should be shown.</li>
<li>When linked/trusted peers are not in the remote roster, they should automatically be added.</li>
<li>Removing a peer should, in addition to having the peer being removed from the local roster, probably have as side-effects to cancel any presence subscriptions from the peer as well as removing the peer from the remote roster.</li>
</ol>

### Other remarks

* Presence subscriptions towards linked peers should automatically - to the extent possible/feasible - go both ways. We should therefore probably try to use pre-approval, automatic presence subscriptions, and perhaps also other mechanisms, to try to make sure that users have presence subscriptions both from and to trusted peers.

## Design: Local vs Remote roster

The table below shows what to do depending on if a peer is Present (To/From) or Not Present (From/None). These states could only be updated through a roster push or the initial roster retrieval.

<table>
<tr><th></th><th>1. Unknown</th><th>2. Unlinked</th><th>3. Linked</th><th>4. Ignored</th></tr>
<tr><td>Present (To/From)</td><td> 2. </td><td>-</td><td>-</td><td>-</td></tr>
<tr><td>Not Present (From/None)</td><td> - </td> <td> 1. / 2. (a) </td><td> 1. / 3. (a)</td><td>-</td></tr>
</table>
a. The user should be presented with a choice to either 

  * re-add the remote peer
  * remove the local peer
  * ignore the peer for now

