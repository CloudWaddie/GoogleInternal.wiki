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
a = Array | null