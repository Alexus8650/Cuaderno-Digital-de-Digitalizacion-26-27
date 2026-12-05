# Encriptación
Este apartado es muy interesante. La encriptación se usa para comunicarte con alguien sin que otras personas se enteren. Nosotros hemos trabajado dos tipos de encriptación:
- El cifrado simétrico
- El cifrado asimétrico


## El cifrado simétrico
Este es el más sencillo. Para que dos personas puedan comunicarse necesitan poder tener una clave, por ejemplo "perro". Esto funciona de palabra de encriptación. Sistemas como el algoritmo AES (el más usado de este tipo) son libres y los puede usar quién quiera. Aquí tenemos una página web en la que puedes encriptar: [CifrarOnline](https://cifraronline.com/)


El problema es que si no puedes ver en persona a alguien para decirle la contraseña y se la envías por internet, los hackers pueden interceptar la contraseña y escuchar tus conversaciones perfectamente. De ahí surgío el sistema asimétrico.


## Sistema asimétrico
El sistema asimétrico nos permite compartir una contraseña por internet sin miedo a que nos la intercepten. Este en vez de una contraseña tiene dos, una pública y otra privada. Lo que encriptes con la pública solo se puede desencriptar con la privada.

Existen sistemas como el RSA o el ECC que funcionan así:
- El primer paso es crear la llave privada y pública.
- Luego le compartes la llave pública a tu amigo (esta la puede conocer quién sea, no tiene peligro que la intercepten).
- Ahora él tiene que, con la llave pública, cifrar la contraseña con la que vais a comunicaros y enviarte el texto cifrado.
- Y por último lo descifras tú con la llave privada.

Esto hace que los dos sepáis la contraseña y poder empezar a comunicaros como en el primer sistema. Esta página web ayuda al proceso: [BeeTools](https://0x0bee.com/es-ES/tools/rsa)


## Trabajo y HASH
Tuvimos que comunicaron con un compañero de clase con el primer y segundo sistema de encriptación. A parte, el profesor también nos explicó a como funcionaba la función HASH. Esta función lo utilizan los rúters, las páginas de registro, la firma de documentos digitales o las criptomonedas entre otros.

Este sistema lo que hace es que encripta una cosa pero no hay manera de desencriptarlo, y encima de eso, un texto con un espacio de diferencia tiene un cifrado totalmente distinto de principio a fin. Esta página web ayudará a entenderlo: [Hashes](https://hashes.com/es/generate/hash)
