# Futel Events

A pathetic attempt to document all of the events that this
system generates. They are broken down into categories and 
grouped base on similar function.

## Operator

Events that are related to operator functions.

### `outgoing_operator_operator_menu`

Generated when an outbound call to an operator reaches the “accept call” IVR menu. The operator can press `0` to accept the queued caller. [`ivrs_operator.json`](https://github.com/futel/dialplan-functions/blob/main/app-dialplan/chalicelib/assets/ivrs_operator.json#L11-L23) defines the menu and [`outgoing_operator_accept()`](https://github.com/futel/dialplan-functions/blob/main/app-dialplan/chalicelib/ivr_destinations.py#L53-L73) handles acceptance.

### `outgoing_operator_empty`

Generated when an operator call or queue lookup finds that no caller is waiting. It also can be produced after a queue callback determines the caller is gone, and it plays “you are too late” before hanging up. [`ivrs_operator.json`](https://github.com/futel/dialplan-functions/blob/main/app-dialplan/chalicelib/assets/ivrs_operator.json#L24-L27) defines this response, and [`outgoing_operator_pre()`](https://github.com/futel/dialplan-functions/blob/main/app-dialplan/chalicelib/ivr_destinations.py#L75-L91) checks queue emptiness.

### `outgoing_operator_operator`

Generated when the system places an outbound call to a configured operator number. The IVR first checks whether the queue is empty, then proceeds to the operator accept menu. [`ivrs_operator.json`](https://github.com/futel/dialplan-functions/blob/main/app-dialplan/chalicelib/assets/ivrs_operator.json#L6-L10) and [`_enqueue_operator_call()`](https://github.com/futel/dialplan-functions/blob/main/app-dialplan/chalicelib/dialers.py#L267-L293) define this step.

### `outgoing_operator_caller`

Generated when a caller selects the operator option from an outgoing phone menu. It introduces the hold message and redirects the call into the operator queue. [`ivrs_operator.json`](https://github.com/futel/dialplan-functions/blob/main/app-dialplan/chalicelib/assets/ivrs_operator.json#L2-L5) defines the context; the menu choices are configured in [`ivrs_outgoing.json`](https://github.com/futel/dialplan-functions/blob/main/app-dialplan/chalicelib/assets/ivrs_outgoing.json#L15-L21).

### `outgoing_operator_enqueue`

Generated when a caller reaches the function that adds their call to the Twilio `operator` queue. The queue uses a wait callback and a leave callback. [This enqueue implementation](https://github.com/futel/dialplan-functions/blob/main/app-dialplan/chalicelib/ivr_destinations.py#L39-L50) also defines those callback URLs.

### `outgoing_operator_leave`

Generated when a caller’s wait callback resumes and the call leaves the Twilio operator queue. It also identifies whether the caller was actually bridged to an operator. [`outgoing_operator_leave()`](https://github.com/futel/dialplan-functions/blob/main/app-dialplan/chalicelib/dialers.py#L409-L457) is called by Twilio’s queue `action` URL.

### `enqueue_operator_wait`

Generated while a queued caller is playing hold music and waiting for an operator. It also triggers the system to call all configured operator numbers. [The wait callback](https://github.com/futel/dialplan-functions/blob/main/app-dialplan/chalicelib/dialers.py#L322-L343) leaves the queue after the hold period.

### `operator`

Generated after a caller who was not connected to an operator finishes leaving a voicemail message. The queue-leave handler redirects to `/record?action=operator`, and [`after_record()`](https://github.com/futel/dialplan-functions/blob/main/app-dialplan/chalicelib/dialers.py#L350-L368) publishes the action name when recording completes. The redirection is defined in [`outgoing_operator_leave()`](https://github.com/futel/dialplan-functions/blob/main/app-dialplan/chalicelib/dialers.py#L446-L457).

### `outgoing_operator_accept`

Generated when an operator accepts a caller and the system begins connecting them by dequeuing the next caller. This function first checks for a queue race: if no caller remains, it redirects to the empty-queue message instead. [See `outgoing_operator_accept()`](https://github.com/futel/dialplan-functions/blob/main/app-dialplan/chalicelib/ivr_destinations.py#L53-L73).

### `outgoing_operator_completed`

Generated only when Twilio reports `DequeueResult=bridged`, meaning an operator and caller were successfully connected and the bridge subsequently ended. [`outgoing_operator_dialer_status()`](https://github.com/futel/dialplan-functions/blob/main/app-dialplan/chalicelib/dialers.py#L295-L320) publishes this after receiving the bridge result.

### `outgoing_operator_dialer_status`

Generated whenever Twilio calls the operator dial status callback after an operator call attempts to dequeue a caller. It is emitted before the callback examines whether the result was `bridged`, `queue-empty`, or another value. [See the dial status callback](https://github.com/futel/dialplan-functions/blob/main/app-dialplan/chalicelib/dialers.py#L295-L320).

### `operator_incoming`

This name is used by the incoming-phone menu for the `0`/operator route. [`ivrs_incoming.json`](https://github.com/futel/dialplan-functions/blob/main/app-dialplan/chalicelib/assets/ivrs_incoming.json#L13-L17) maps “for the operator” to `operator_incoming`, but this event name does not appear as an explicit `metric.publish()` call in the current repository.