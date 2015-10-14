# Peer state-transition matrix

The following (incomplete) table shows the possible state transitions in regards to peers. The columns represent (numbered) states, and the rows represent events. The cells show the new state, or a dash if the transition is not allowed. The cells also sometimes link to a note found below the table.

<table>
<tr><th></th><th>1. Undefined</th><th>2. Trusted</th><th>3. Ignored</th></tr>
<tr><td>Peer Added</td><td>2</td><td>-</td><td>2</td></tr>
<tr><td>Peer Ignored</td><td>3</td><td>3</td><td>-</td></tr>
<tr><td>Peer Unignored</td><td>- (a)</td><td>-</td><td>1 (a)</td></tr>
</table>

## Notes

<ol type="a">
<li>It may also make sense to transition to <em>Trusted</em> here (making the action equivalent to <em>Peer Added</em>). Also, we could revert back to whatever the state was before the peer was ignored.</li>
</ol>

## Other remarks

* <em>Undefined</em> means that we have not yet decided whether to trust or ignore the peer. No information is revealed to the peer while in this state. The peer cannot be linked/unlinked or ignored while in this state. An <em>Undefined</em> peer refers to a peer that we know about for some reason, but has not trusted or ignored yet. It could be an address received from the XMPP roster, or an address communicated to us in another way.
* <em>Trusted</em> means that we show our presence (and any other (future) "public" information related to ourselves) to this peer. Trusted peers can be either linked or unlinked, but they cannot be ignored.
* <em>Ignored</em> means that the peer should be recorded as irrelevant for Pontarius purposes. The peer should generally not be visible in the user interface (however, we should allow for the possibility of inspecting ignored peers, as well as “unignoring” ignored peers).
