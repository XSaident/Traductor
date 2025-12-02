Lenguaje – Analizador Léxico y Sintáctico

Este proyecto implementa un analizador léxico (Lexer) y un analizador sintáctico (Parser) para un mini lenguaje con sintaxis similar a C.
Incluye validación estructural, detección de errores y generación de pruebas automatizadas.

 Características principales
 Lexer (Analizador Léxico)

Identifica tokens como:

Tipos (int, float, string)

Palabras reservadas (program, var, print)

Identificadores

Números enteros y flotantes

Cadenas entre comillas "texto"

Paréntesis, llaves, comas, operadores y punto y coma

Detecta:

Caracteres inválidos

Tokens inesperados

 Parser (Analizador Sintáctico)

Valida estructuras como:

 Programas válidos:
program Nombre() {
    int x;
    float y;
    x = 10;
    print(x);
}


El parser soporta:

Declaraciones de variables

Declaraciones de funciones

Asignaciones

Llamadas a funciones

Listas de parámetros

Listas de argumentos

Bloques con llaves { }

También:

Genera mensajes de error amigables

Continua parsing aun después de un error (modo pánico)

Estructura del Proyecto
ProyectoFinal/
│
├── lexer.py
├── parser.py
├── main.py
│
├── samples/
   ├── valid/
   │   ├── valido.src
   │   ├── registro.src
   │   
   └── invalid/
       ├── errores1.src
       ├── error.src


Uso del programa

Ejecuta el analizador completo con:

python main.py archivo_fuente.src


Ejemplo:

python main.py samples/valid/valido.src

 main.py – Funcionamiento

Lee el archivo fuente.

Pasa el código por el lexer.

Luego por el parser.

Si hay errores, los imprime en pantalla.

Si no hay errores, muestra el mensaje:

El análisis sintáctico finalizó sin errores.

 Pruebas automatizadas

El proyecto incluye scripts de prueba con unittest.

Ejecutar pruebas:

python -m unittest


Ejemplo de test:

Verifica que el lexer genera tokens correctos.

Verifica que un archivo completo inicia con PROGRAM.

Verifica que existen tokens NUMBER, ID, etc.

Ejemplo de programa válido
program SistemaUsuarios() {
    string usuario;
    int edad;
    float saldo;

    usuario = "Claudia";
    edad = 28;
    saldo = 1500.75;

    print(usuario);
    print(edad);
    print(saldo);
}

Ejemplo de programa inválido (usado para pruebas)
program DemoErrores() {
    int edad
    string nombre;
    edad = 20;
    print(nombre;
}


Errores detectados:

Falta punto y coma en int edad

Falta paréntesis en print(nombre;

Requisitos

Python 3.8+

No requiere librerías externas

Autor

Proyecto generado como parte de un compilador básico para análisis de sintaxis y tokens.

Licencia

Uso académico / libre.
