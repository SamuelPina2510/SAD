# Defensa · Variante 1
## Paso 1 · La avería
- Pruebas que se pusieron en rojo: Se pusieron en rojo A5, A5b, A6 y A6b
- Qué miré para encontrarla (orden y lo que vi):mire fw/nftables.conf
- Qué estaba mal y por qué rompía esas pruebas: estaba mal esta línea: iifname "dmz" oifname "lan" drop
- Cómo lo arreglé: lo he arreglado borrando la línea que daba fallo







## Paso 2 · El cambio
- La regla que he puesto o cambiado (cópiala):
- En qué tabla y cadena, y por qué ahí:
- Lo que sale en la comprobación:
- Pruebas del comprobador que cambian, y por qué: