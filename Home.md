# Golosary 
### Event

A some action in any part of closed system.

### Event token

An event "name" in dot-notation.

Token may consist of different pats. Each part can represent own domain or level. Composition of event token is defined by system architector.

Typical event token is like `domain.entity.action` or `auth.user.password_change`, or `app.log.error`.

Token can be separated on domains by dot (`.`).


### Auth

There is 4 types of auth:
1. **No auth** _(id=0)_ - any action in event system will be allowed
2. **Token auth** _(id=1)_ - any action in event system will be checked by 'token' component.  
3. **Name auth** _(id=2)_ - any action in event system will be checked by 'name' component. 
4. **Named token auth** _(id=3)_ - any action in event system will be checked by pair of 'token'-'token name' components. In general, this is a classic name-password pair, but reversed.

ID is counting as a bitwise `or` operation with presented auth component types:
**AUTH_TYPE_NO_AUTH    = 0x0**
**AUTH_TYPE_TOKEN      = 0x1**
**AUTH_TYPE_TOKEN_NAME = 0x2**

### Dispatcher

A part of system that produce events.

### Subscriber (listener)

A part of system that consume events. 

Subscribers can listen for multiple events by token mask. Listeners will be notified in case of:
1. Full matching with excepted token and event token.
2. Partial matching with wildcards (`*`). Wildcard are can be any of one token domain. For example, a token like `entity.*` means, that all subscriber for `entity.<any_word>` will receive event.
3. Partial matching with sharp (`#`). Unlike wildcard, sharp will replace all remains token domain on right side. For example, a token like `entity.#` means, that all subscriber for `entity.attribute.action` or `entity.attribute` will receive event.

### Source Tag

Application tag.

# Idea
Provide a way to organized highly-performance-async-event-driven system with lot of ways to execute subscribers and give a way to flexible configuration each step of execution.

# Architecture
There is 2 main parts of system: supervisor and clients.

## Supervisor 
A server-side of system which control all events in some domain. A typical system may have a several of supervisor servers each of which are independent to another. But also, some supervisors can sync they state for consistency.

A supervisor register new subscribers, receive new events and lookup for event consumers.

## Client
Is an application that only produce or receive some events using one of client libs.

Client is communicate only with supervisors and ignore other clients. 
Client can be activated with some events by any supported way not even by supervisor.

# Communication Protocol Description

A basic client-server communication is based on raw sockets, but also can be extended with HTTP(s).

## Client Payload
Independ of transport way, payload format are default and can't be changed directly.

Each client message to server are encoded by next rules:
1. First byte - auth type byte (id of used auth). Now we using two lowers bits.
2. Next, if has an AUTH_TYPE_TOKEN bit in auth - first byte it's a token size in bytes, next - N bytes of token (N from 1 to 255).
3. Next, if has an AUTH_TYPE_TOKEN_NAME bit in auth - first byte it's a token name size in bytes, next - N bytes of token name (N from 1 to 127).
4. Next - payload data.
5. LF byte at the end required!

Payload data is a standart JSON RPC string with next fields:
* `jsonrpc` - must be `2.0`
* `method` - remote calling method name
* `id` - generated message identity
* `params` - method arguments

## Common Types

### EventBundle
* *class* - `string` - an event source class
* *token* - `string` - event token
* *payload* - `mixed` - event payload data
* *payloadType* - `mixed` - event payload data type

### EventDescriptor
* *sourceTag* - `string` - application/script tag that raised event
* *event* - `EventBundle` - an event bundle 
* *firedAt* - `int` - a timestamp of event dispatching in microseconds since UNIX epoch
* *delay* - `int` - delay before event can be caught by subscribers
* *dispatcher* - `int` - a dispatcher language identifier. (`PHP=1`)

### SubjectNotifyInfo
* *type* - `int` - a subject notify way identifier. (`CLI=1`, `HTTP=2`)
* *extra* - `string` - a way extra data, file path or remote script location where is listener located.
* *sourceHash* - `string` - a way uniq identifier

## Server JSON RPC Methods

|    |    |
|----|----|
| Method      | fireEvent |
| Description | Sending single event to serve |
| Parameters  | 1. Encoded string of `EventDescriptor`. By default, string encoded in JSON, but encoder _may_ be updated for any implementation, if server and clients are support and both knows about used encoder protocol.
| Returns | Nothing |

|    |    |
|----|----|
| Method      | register |
| Description | Register new subscriber |
| Parameters  | 1. A string of source tag <br /> 2. `SubjectNotifyInfo[]` - array of subjects for registration.
| Returns | Nothing |

|    |    |
|----|----|
| Method      | unregister|
| Description | Unregister subscribers |
| Parameters  | 1. A string of source tag <br /> 2. `SubjectNotifyInfo[]` - array of subjects for cancel their registration.
| Returns | Nothing |

|    |    |
|----|----|
| Method      | unregisterall |
| Description | Unregister all subscribers for passed source |
| Parameters  | 1. A string of source tag  
| Returns | Nothing |
