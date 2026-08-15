This tutorial assumes you understand how to use devtools. I will be using google chrome on the Gemini website for this.

In this tutorial we will reverse a few functions, starting with the RPCId otAQ7b.
<img width="683" height="404" alt="image" src="https://github.com/user-attachments/assets/05828924-18c3-4d95-9173-fdb157fd9c01" />

The first thing to do is find where it is registered. In Google's apps, they use something called the [Google Closure Compiler](https://github.com/google/closure-compiler). You don't really need to know much about this but it is useful information. So let's look at the registration call for "otAQ7b". 

<img width="432" height="159" alt="image" src="https://github.com/user-attachments/assets/358f0459-397a-4491-aa87-a5831060ea72" />

Here you can see that it creates an instance of the class "yD". We will look into this a bit more later, but for now understand it is the Unary RPC Method Descriptor. Again, I will explain this in more detail later. Let's understand the arguments needed:

`Ybc = new _.yD(obfuscatedMethodId: string, requestSchemaClass, responseSchemaClass, options: array)`

Now in this case, we can easily see from looking that the obfuscatedMethodId otAQ7b corresponds to /BardFrontendService.GetUserStatus. But why is this? Well, if we use a debugger in chrome we can see that the options array goes like this:
[name, value, name, value...]
For example the property name is _.Sg and the value has a few properties, defaultValue which is null and id which is unobfuscatedRpcId. We can also see that _.Pg is "frontendMethodType" so in this case frontendMethodType is 1. Because they used !0 it implies that the only options are 1 or 0, so it's probably a true or false in the original code. The important info is the requestSchemaClass and the responseSchemaClass. Let's look into them:
We can see that all request and response schemas extend `_.k`. This is Google's base **`jspb.Message`** (JavaScript Protocol Buffer) class. It provides the core methods for managing the underlying data array:

* **`constructor(a, b, c)`**: Initializes the message's internal backing array (`this.Zj`). Google Protobufs in JS store field values inside a compact sparse array indexed by field tag numbers, and `_.Mba` initializes this structure with internal state bitmasks.
* **`toJSON()`**: Transforms the internal array structure and nested sub-messages into a clean JSON-serializable format. This is automatically invoked whenever `JSON.stringify()` is called on the instance.
* **`serialize(a)`**: Serializes the message into the exact wire-format string (e.g., `"[null, \"value\", 1]"`) used in outgoing `batchexecute` HTTP payloads.
* **`clone()`**: Performs a deep clone of the message and its backing array to ensure mutations don't affect previous references.
* **`isImmutable()`**: Returns a boolean indicating whether the message instance has been frozen/locked to prevent modifications.


Let's look at the constructor. It takes 3 args: a, b, and c. Then it runs  this.Zj = _.Mba(a, b, c, 2048).

_.Mba is the backing-array normalizer and metadata initializer in Google’s JavaScript Protocol Buffer (jspb) runtime.

Whenever a Protobuf message is created—either as a fresh message (new Message()) or deserialized from incoming JSON—_.Mba sets up the underlying JavaScript array, validates its internal state, unpacks extension objects, and attaches bitmask flags under a hidden symbol (_.Na).

### But what is a backing array?
In normal JS, objects are stored as key value pairs. In Google's protobuf implementation (jspb - https://github.com/protocolbuffers/protobuf-javascript) they do it is a flat array, where each index is the value corresponding to the same key at that index. So let's look at those args:
a = Takes the raw array, if null, a new array is being created
b = The split point. Field tags below b are stored directly as array slots; field tags above b are stored in an overflow/extension dictionary object.
c = Message ID / Header: An optional type identifier placed at a[0] (used in some polymorphic message formats). String or number.
d = A number. Initial state bit flags to merge (e.g., 2048 passed from _.k's constructor).

If we are creating a new message:
Sets default state flags e = 32.
If a message header c is required:
    Sets a = [c] (index 0 is reserved for the type tag).Flips bit 128 (0x80) to mark that index 0 is occupied by a message ID.
If a pivot b is specified, it packs b into bits 14–23 of the bitmask:
    1023 is 10 bits (0x3FF), meaning pivots can be up to $1023$.-16760833 is ~(1023 << 14) to clear old pivot bits before setting new ones.

If it is an existing array:
Throws Error("E") if a is not an Array.

Reads existing flags from a[_.Na].

Throws Error("F") if the array is locked/owned (1 & e).

Throws Error("G") if the array has been marked destroyed/detached (256 & e).

If bit 64 is already set (e & 64), the array was already initialized, so it updates flags and returns immediately.

Throws Error("H") if a message header c was expected at a[0] but didn't match.

In Google's compact wire format, sparse high-tag fields or unknown extension fields are grouped into a plain dictionary object { "105": val, "200": val2 } placed as the very last element in the array.

It inspects the last element. If it's a plain object {}:

        It loops through keys (for (var p in t)).

        Any field tag smaller than the pivot g is migrated out of the object and into a direct array slot: c[f + b] = t[p]; delete t[p];.

        Throws Error("J") if the pivot index exceeds 1024.

        Recomputes and packs the pivot into bits 14–23.

Pivot Calculation for Standard Arrays:

    If there's no trailing object, it computes the pivot based on the length of the array (Math.max(b, ...)).

    Throws Error("K") if the calculated pivot exceeds 1024.


To be honest, lots of this isn't needed to know but I've added it just in case. You really can skip knowing it.

Bit | Hex | Meaning
-- | -- | --
1 | 0x01 | Read-only / Immutable lock.
32 | 0x20 | Base initialized flag for new arrays.
64 | 0x40 | Array has been processed and normalized by _.Mba.
128 | 0x80 | Header flag: array has a message ID at a[0].
256 | 0x100 | Detached / Invalid state.
2048 | 0x800 | JSPB validation/tracking mode flag (passed as d).
14–23 | (tag << 14) | 10-bit integer storing the pivot index (0–1023).


So let's look at that and I'll provide some pseudo-code.

<img width="410" height="145" alt="image" src="https://github.com/user-attachments/assets/1ff8176f-1fa1-4f40-8fd2-a35be791776e" />

We can see the request schema.

ypa is like a presence checker.. It uses _.ji which is hasSubMessage. hasSubMessage takes this, the field you want (e.g. ClientContext) and its id. 