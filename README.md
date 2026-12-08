# Volt

Builds de ítems y runas según el equipo rival para el LoL: en la selección de campeones y
durante la partida, en la Grieta del Invocador y en ARAM: Caos. Uso personal.
Volt no está avalado por Riot Games.

## Instalar

1. Abre la [última versión](https://github.com/Allez10/volt-versiones/releases/latest) y, en
   **Assets**, baja `Volt-X.Y.Z.zip`.
2. Descomprime **todo** el zip (clic derecho → "Extraer todo"). No lo abras desde dentro del
   zip: le faltarían archivos.
3. Doble clic en "Instalar Volt". No pide permisos de administrador.
4. Si Windows muestra "Windows protegió tu PC", pulsa "Más información" y después
   "Ejecutar de todas formas" (Volt no tiene una firma digital de pago).
5. Volt se abre sola y queda en el escritorio y en el menú Inicio. Lee `LEEME.txt` (está
   en la carpeta que descomprimiste): ahí dice cómo usarla.

Después de instalarla, la carpeta descomprimida y el zip se pueden borrar.

## Después se actualiza sola

Al abrirla y cada 6 horas, Volt mira aquí si hay una versión nueva. Si la hay, la baja y
la instala la próxima vez que la abres con el LoL cerrado (o al pulsar "Actualizar ahora").
No envía nada tuyo: solo descarga. Se apaga en Ajustes: "Actualizar automáticamente".

## Qué hay en cada versión

- `Volt-X.Y.Z.zip`: el programa.
- `version.json`: el número de versión, qué cambió, y el tamaño y el sha256 del zip.
- `version.json.firma`: la firma del autor. Volt instala una versión nueva solo si esta
  firma valida con la clave que trae dentro, y si el zip es exactamente el que dice
  `version.json`. Así nadie más puede mandarte otro programa haciéndose pasar por
  Volt.

El código no está aquí.

## Lo que Volt nunca hace

Por las reglas de Riot: no lee la memoria del juego, no se mete en su dibujo, no juega ni
elige por ti y no muestra nada que el juego no muestre (ni tiempos de definitivas, ni
hechizos de invocador, ni temporizadores). Usa solo las API oficiales que el cliente del
LoL abre en tu PC y los datos públicos del parche. No guarda nombres de jugadores ni la
contraseña del cliente.
