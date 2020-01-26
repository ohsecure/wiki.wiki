# FORMATOS BASICOS EN BOOSNOTE

## 1.- HEADING (ENCABEZADOS)

# H1

## H2

### H3

ESTANDAR

## 2.- ENFASIS

*CURSIVA*
**NEGRITA**
~~TACHADO~~~

## LISTAS PLEGABLES

<details><summary> lista plegable</summary>
- primero- <br>
· segundo <br>
· tercero <br>

## LISTA

primeria forma

- uno
- dos
- tres

segunda forma

* uno
* dos
* tres

tercera forma
+ uno
+ dos
+ tres

## links

[Boostnote](https://boostnote.io)

## checkbox

- [X] uno
- [X] dos
- [ ] tres

## AGRUPACION

> uno
> dos 
> tres

## LINEA HORIZONTAL

una forma
***

segunda forma
* * *

tercera forma
___

## INSERTAR IMAGEN
![Image title](https://boostnote.io/assets/img/logo.png)

## INSERTAR CODIGO FUENTE

```go
package main
import "fmt"
func main() {
       fmt.Println("Hello, Go!")}
```

## TABLAS

|ID|NOMBRE|
|:-|:-|
|1|ISAAC|
|2|ISAY|
|3|JACIEL|
|4|IXCHEL|

## LATEX

$$

/mathrm{e}^{/mathrm{i}/theta} = /cos(/theta) + /mathrm{i}/sin(/theta)

$$

## DIAGRAMA DE FLUJO

 ```flowchart

st=>start: Inicio:>https://zaczan.com
e=>end:>https://zaczan.com
op1=>operation: primera Operacion
sub1=>subroutine: subrutina
cond=>condition: si o no?:> http://www.google.com
io=>inputoutput: atrapa algo…
st->op1->cond
cond(yes)->io->e
cond(no)->sub1(right)->op1

```
## SECUENCIAS

```sequence

Title: esta es mi secuencia

inicio -> segundo: linea normal 
segundo --> tercero: linea truncada
tercero ->> cuarto: flecha abierta
cuarto -->> inicio: de regreso flecha truncada abierta

```

## UML 

@startuml
actor actor
agent agent
artifact artifact
boundary boundary
card card
cloud cloud
component component
control control
database database
entity entity
file file
folder folder
frame frame
interface  interface
node node
package package
queue queue
stack stack
rectangle rectangle
storage storage
usecase usecase
@enduml