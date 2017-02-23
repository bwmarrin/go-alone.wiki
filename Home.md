Welcome to The Go-Alone Wiki!
================================
<img align="right" src="https://raw.githubusercontent.com/wiki/bwmarrin/go-alone/8bitsword.png">



1. <a href="#what">What Is Go-Alone?</a>
1. <a href="#purpose">What Is Go-Alone For?</a>
1. <a href="#problem">What Problem Does Go-Alone Solve?</a>

<a name="what" />
## What Is Go-Alone?

go-alone is a [Go](https://golang.org/) package that provides A very simple to 
use HMAC signer and unsigner that tries to be fairly performant.  This is useful
for one-time email tokens, authentication tokens, or to cryptographically sign 
any arbitrary data so that it can be transmitted or stored in an unsecure way 
but is tamper proof so when it comes back to you, you can verify that it is 
exactly the same data that you originally signed.

The development of go-alone was highly influenced by the popular [itsdangerous](http://pythonhosted.org/itsdangerous/)
python library.  The tokens go-alone creates are very similar to itsdangerous 
tokens however they are not compatible with each other. go-alone uses a faster
integer optimized base58 coding for timestamps and does not have the "Salt" or
serializer features of itsdangerous. Both of those things can still be 
accomplished. You can prepend your "Salt" key to the secret (this is how salting 
is done in itsdangerous) and use any of the existing Go serializers before 
passing the data to go-alone for signing.

go-alone tokens solve a similar problem to what [JSON Web Tokens](https://jwt.io/)
solve. However go-alone tokens are smaller so they take less bandwidth and time
to transmit across networks and of course less space to store.  
<a name="purpose" />
## What Is Go-Alone For?

<a name="problem" />
## What Problem Does Go-Alone Solve?
