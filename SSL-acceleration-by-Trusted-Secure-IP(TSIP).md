# outline
* RX family has a model which installs security IP called Trusted Secure IP
* RX72N Envision Kit adopts the model.
* Trusted Secure IP is a cipher circuit in plain words.
* A cipher circuit often refers to those which perform high-speed operation of cryptographic algorithm such as AES, RSA, SHA and elliptic curve.
* Trusted secure IP does not only have the above mentioned feature but also have a function to securely guard the key data for cryptographic operation inside the circuit.
    * When retaining the key data in the nonvolatile memory, Trusted secure IP has a mechanism to encode and pick it out of the circuit
* Furthermore, Trusted Secure IP has a flexible design to support various cipher use modes 
    * For example, a complicated mechanism of SSL (the name after standardization is TSL) can be supported by combining with a software.
        * TSL retaining "premaster secret" which is the principle of cipher key and "session key" after key exchange inside the circuit to make them completely invisible from the CPU side.
            * This maintains the system in a safe condition, because even in a state in which memory dump can be executed from outside the chip due to software malfunction, only encoded "premaster secret" and "session key" exist on the memory.
* Refer to the following page for a primitive mechanism and performance
    * https://github.com/renesas/rx72n-envision-kit/wiki/1-Trusted-Secure-IP%E3%83%89%E3%83%A9%E3%82%A4%E3%83%90#trusted-secure-ip%E3%83%89%E3%83%A9%E3%82%A4%E3%83%90-%E9%8D%B5%E7%AE%A1%E7%90%86%E3%81%AE%E6%A6%82%E5%BF%B5
* In addition, when having MCU of 100 MHz class perform software processing of TLS communication, the maximum speed is several Mbps. However, it has been confirmed that by using Trusted Secure IP it can be accelerated to 40 Mbps.
  * Seeking to improve this by performing tuning

# The following is under construction
