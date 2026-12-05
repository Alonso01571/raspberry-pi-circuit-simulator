# IMAT Pi Simulator

Simulador en Unity de circuitos con Raspberry Pi: se montan componentes en una protoboard, se escribe un programa en Python con una API tipo `gpiozero` y se ve cómo responde el circuito. Proyecto final de Paradigmas de la Programación (3.º de Ingeniería Matemática, Comillas ICAI, curso 2026-2027).

## Qué hace

- **Componentes:** Raspberry Pi, LED, resistencias, pulsador, potenciómetro, LDR, servo, conversor MCP3008, cables y la placa IMAT HAT.
- **Modelo eléctrico:** construye la *netlist* del circuito y la resuelve con análisis nodal; detecta fallos como cortocircuitos.
- **Intérprete de Python propio:** lexer, parser, AST y runtime escritos en C#, con una API compatible con `gpiozero` (`LED`, `Button`, `PWMOutputDevice`, `AngularServo`, `MCP3008`…).
- **IA:** enrutado automático de cables en la protoboard con A\*.
- **Modo retos:** objetivos con victoria, derrota y reinicio de la partida.

## Arquitectura

El dominio (componentes, modelo eléctrico, protoboard, intérprete, retos y motor de simulación) es C# puro, sin dependencias de Unity, y se prueba con NUnit. La presentación en Unity se suscribe a sus eventos. El detalle está en [docs/arquitectura.md](docs/arquitectura.md), y los requisitos en [docs/requisitos.md](docs/requisitos.md).

```
Assets/Scripts/Domain/   Lógica del simulador (C# puro)
Assets/Scenes/           Escena principal de Unity
tools/DomainTests/       Tests del dominio con NUnit
docs/                    Requisitos, arquitectura, hardware y diagramas UML
```

## Cómo ejecutarlo

1. Instala Unity **6000.0.85f2** desde Unity Hub.
2. Abre esta carpeta como proyecto y carga `Assets/Scenes/Main.unity`.
3. Pulsa *Play*.

Para ejecutar los tests del dominio sin abrir Unity:

```bash
dotnet test tools/DomainTests/ImatPiSim.Domain.Tests.csproj
```

## Autor

Alonso Bernabé.
