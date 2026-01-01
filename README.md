# 💰 Conversor de Monedas

<p align="left">
   <img src="https://img.shields.io/badge/Status-Terminado-green">
   <img src="https://img.shields.io/badge/Java-17+-orange">
</p>

## 📝 Descripción
Este proyecto es parte del desafío **Challenge ONE (Oracle Next Education)** de Alura Latam.

Consiste en un **Conversor de Monedas** desarrollado en el lenguaje Java. El programa realiza solicitudes a la API [ExchangeRate-API](https://www.exchangerate-api.com/) para obtener tasas de cambio en tiempo real y realizar conversiones entre diferentes divisas.

## ⚙️ Funcionalidades

El sistema permite realizar las siguientes conversiones a través de un menú interactivo en la consola:

* **USD a ARS** (Dólar a Peso Argentino)
* **ARS a USD** (Peso Argentino a Dólar)
* **USD a BRL** (Dólar a Real Brasileño)
* **BRL a USD** (Real Brasileño a Dólar)
* **USD a COP** (Dólar a Peso Colombiano)
* **COP a USD** (Peso Colombiano a Dólar)

## 🛠️ Tecnologías Utilizadas

* **Java SE** (Versión 17 o superior)
* **IntelliJ IDEA** (Entorno de desarrollo)
* **Biblioteca Gson** (Para el análisis de JSON)
* **HttpClient** (Para las peticiones a la API)

## 🚀 Cómo ejecutar el proyecto

1.  Clonar el repositorio:
    ```bash
    git clone [https://github.com/TU-USUARIO/ConversorMonedas.git](https://github.com/TU-USUARIO/ConversorMonedas.git)
    ```
2.  Abrir el proyecto en **IntelliJ IDEA**.
3.  Asegurarse de tener la librería **Gson** configurada en el proyecto.
4.  Ejecutar la clase `Principal.java`.
5.  Seguir las instrucciones en la consola.

## Nota 
Para que el proyecto funcione correctamente, necesitas obtener tu propia API Key en [ExchangeRate-API](https://www.exchangerate-api.com/) y reemplazarla en la clase `ConsultarMoneda.java`.

