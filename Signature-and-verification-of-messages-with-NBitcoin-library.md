Here you can find very simple demo how to use the CompactSignatures from latest [NBitcoin library](https://github.com/MetacoSA/NBitcoin) version of nuget package 7.0.6. 

These functions are used in [VEDriversLite to verify ownership of the NFTs, verify admin server API action, etc.](https://github.com/fyziktom/VirtualEconomyFramework/blob/104-update-nbitcoin-net60/VirtualEconomyFramework/VEDriversLite/Security/ECDSAProvider.cs)

The new version contains new functions for signature and verification. It need as input the hash in uint256 format. The sequence goes like this:

```mermaid
sequenceDiagram
    Alice->>NBitcoin: Calc hash of "Hello Bob, how are you?"
    NBitcoin->>Alice: Hash of message
    Alice->>NBitcoin: Sign the hash
    NBitcoin->>Alice: RecoveryId and Signature
    Alice->>Bob: Message + Signature + Address
    Bob->>NBitcoin: Calc hash of "Hello Bob, how are you?"
    NBitcoin->>Bob: Hash of message
    Bob->>NBitcoin: Recover Alice PubKey from signature
    NBitcoin->>Bob: Alice PubKey
    Bob->>NBitcoin: Calculate Alice Address from PubKey
    NBitcoin->>Bob: Alice Address
    Bob->>Bob: Compare recovered PubKeys/Addresses with received from her
    Bob->>Alice: Trust
```

The simple test code in the C#

```csharp
using NBitcoin;
using System;
using System.Text;

namespace SignaturesTest
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("Hello Crypto World!");
            Console.WriteLine("Example of signature and verification of message!");

            var message = "hello world - " + DateTime.UtcNow.ToString();
            Console.WriteLine("Message" + message);
            Console.WriteLine();

            Console.WriteLine("Creating key..");
            Key alicePrivateKey = new Key(); // generate a random private key
            PubKey alicePubKey = alicePrivateKey.PubKey;
            BitcoinSecret aliceSecret = alicePrivateKey.GetBitcoinSecret(NBitcoin.Altcoins.Neblio.Instance.Mainnet);
            var address = alicePubKey.GetAddress(ScriptPubKeyType.Legacy, NBitcoin.Altcoins.Neblio.Instance.Mainnet);
            Console.WriteLine("Key is created.");

            try
            {
                // Alice Part
                Console.WriteLine("Creating Hash...");
                uint256 aliceHash = NBitcoin.Crypto.Hashes.DoubleSHA256(Encoding.UTF8.GetBytes(message));
                Console.WriteLine("Compact hash is: " + aliceHash.ToString());
                Console.WriteLine("Signing hash...");
                var smsg = aliceSecret.PrivateKey.SignCompact(aliceHash);
                string signature = smsg.RecoveryId.ToString() + "@" + Convert.ToBase64String(smsg.Signature);
                Console.WriteLine("Signature: " + signature);

                // now the side of the Bob
                // Bob received from Alice: Message, Signature, Address
                // First Bob will calc hash of the received message
                Console.WriteLine("Creating Hash...");
                uint256 bobHash = NBitcoin.Crypto.Hashes.DoubleSHA256(Encoding.UTF8.GetBytes(message));
                Console.WriteLine("Compact hash is: " + aliceHash.ToString());

                Console.WriteLine("Verification...");
                var split = signature.Split('@');
                if (split.Length > 1)
                {
                    var sg = Convert.FromBase64String(split[1]);
                    var recoveryId = Convert.ToInt32(split[0]);
                    
                    var sgs = new CompactSignature(recoveryId, sg);
                    Console.WriteLine("Signature loaded.");

                    // This will calculate the public key from signature, recoveryId and hash of the message
                    var recoveredPubKey = PubKey.RecoverCompact(bobHash, sgs);
                    // Then you can calculate blockchain address from public key
                    var pk = recoveredPubKey.GetAddress(ScriptPubKeyType.Legacy, NBitcoin.Altcoins.Neblio.Instance.Mainnet);

                    // Compare recovered address with original
                    Console.WriteLine("Recovered address: " + pk.ToString());
                    Console.WriteLine("Original address: " + address.ToString());
                    if (pk.ToString() == address.ToString())
                        Console.WriteLine("Address created and verified");

                    Console.WriteLine("Public Key recovered: " + recoveredPubKey);
                    Console.WriteLine("Original Public Key is: " + alicePubKey.ToHex());
                    Console.WriteLine();

                    // Or Public keys if you have original public key too
                    if (recoveredPubKey.ToHex() == alicePubKey.ToHex())
                        Console.WriteLine("Message is verified.");
                    else
                        Console.WriteLine("Message is not verified.");
                }

                Console.WriteLine();
                Console.WriteLine("End of the program.");
                Console.WriteLine("Press any key for exit...");
                Console.ReadLine();

            }
            catch (Exception ex)
            {
                Console.WriteLine("Error: " + ex.Message);
            }

        }
    }
}

```

This is the output of the program:

![image](https://ipfs.infura.io/ipfs/Qmbn7VZKbkRdbvqLdx6Ys1bYx1KUkLUsu7H5f8Jh5i5ffj)

