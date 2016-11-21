### Math

#### Method count
According to https://stackoverflow.com/q/4342072/1643723 max number
of methods in class is well below 32767. But we will likely hit a hard cap
much earlier due to the limit on size of methods (65534 bytes of bytecode max).
Opcodes take between 1 byte and 6 bytes, invokedynamic/invokeinterface take 5 bytes,
the rest of invokeXXX take 3 bytes (including invokeSpecial, which is used to call
private class methods). According to https://stackoverflow.com/a/11035468/1643723
an empty switch can have up to 16377 elements at least (so ~4 bytes per element).
We can safely assume, that maximum number of methods within a supported IInterface
is well below 9000 even if we split individual method calls from onTransact
into separate private methods.

### Conclusion

Maximum supported number of methods is 8999.
