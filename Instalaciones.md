## Instalación apio

**`pip3 install -U apio`**<p>
**`apio drivers --ftdi-enable`**<p>
**`apio drivers --serial-enable`**<p>
**`apio install --all`**<p>

Elegir placa, en mi caso IceZUM<p>

**`apio boards --list`**<p>
**`apio init --board icezum`**<p>

con el comando anterior se crear un fichero **`apio.ini`** con la configuración de la tarjeta elegida.

**`$ more apio.ini`**<p>
**`[env]`**<p>
**`board = icezum`**<p>

## Usando Apio con Atom
Siguiendo la [guía](https://github.com/FPGAwars/apio-ide)  <p>

## Iverilog
Instalación:
**`git clone git://github.com/steveicarus/iverilog.git`**