# Esquema del Plan de Negocios
# Sección 6: Estrategia de Marketing y Ventas
## Estrategia B2B

La estrategia B2B es la más conveniente en este caso, ya que el producto está dirigido exclusivamente a la empresa Grupo BIOS. Nuestro modelo de negocio será un SaaS, con un cobro fijo por el uso de la plataforma y un cobro adicional por si se necesita añadir una cantidad más de volumen de datos.

### Definición de Valor y Posicionamiento

**Identificación del Beneficio Clave:** El modelo predice la pérdida de clientes (churn) en la empresa, por lo tanto, el beneficio clave es el aumento en la retención de clientes y el valor del ciclo de vida del cliente (CLV).

### Segmentación y Público Objetivo

Teniendo en cuenta que nuestro cliente es Grupo BIOS, la plataforma está dirigida a un negocio. En este caso, hemos decidido implementar un modelo B2B, esto se debe a:

* Mejor rendimiento.

* Obtener mejor calidad de imágenes.

* Mitigación de riesgos de mercado o de producción.

# Section 7: Finanzas


<img width="650" height="550" alt="esteestabueno drawio" src="https://github.com/user-attachments/assets/dbba9796-5380-4cb6-a6ad-9a1df42be66c" />



## Explicación “Otras fuentes”

* En cuanto al personal: Se debe a la necesidad de financiar perfiles especializados que el equipo emprendedor no puede cubrir del todo, como consultores externos en biotecnología, asesores legales para la parte de propiedad intelectual y personal técnico para validaciones.

* En cuanto a equipos: Aquí básicamente se contempla la cofinanciación o subsidios para adquisición de equipos y dispositivos de medición, los cuales son costosos y no pueden ser asumidos solo por el emprendedor.

* En cuanto a software: Aquí los recursos se destinan a la adquisición de licencias y servicios tecnológicos que soportan el desarrollo, entrenamiento y despliegue del modelo predictivo. Entre los principales componentes se incluyen:
-Python (lenguaje base del desarrollo) con librerías especializadas como Scikit-learn la cual estamos implementando para este proyecto
-Entornos un poco más profesionales de desarrollo como Anaconda Enterprise o JupyterHub (para trabajo colaborativo en la nube).
-Power BI Pro o Tableau Desktop para la visualización de resultados y creación de tableros ejecutivos.
-Google Cloud Platform (BigQuery, Vertex AI) o AWS SageMaker para la gestión y entrenamiento de modelos a gran escala.


* En cuanto a materiales: Se requieren insumos recurrentes relacionados con el procesamiento y análisis de datos, tales como licencias de software especializado, servicios en la nube (en este caso se pensó en conexcol cloud el cual brinda servicios de nube privada), almacenamiento de información, y herramientas computacionales requeridas para el desarrollo, entrenamiento y validación del modelo predictivo. 

* En cuanto a salidas de campo: : No se contemplan salidas de campo, ya que el desarrollo del modelo predictivo se realizará con base a   datos históricas y registros digitales suministrados por la empresa. Las actividades de validación y análisis se llevarán a cabo de forma interna mediante herramientas computacionales y entornos virtuales.

* En cuanto a material bibliográfico: Acá hace referencia a informes históricos de desempeño comercial, protocolos de manejo y procesamiento de datos sensibles, y documentación sobre la estructura la segmentación y la naturaleza de las variables encriptadas. las bases de datos internas necesarias serían: la base histórica de ventas (cantidad, frecuencia, valor y tipo de producto comprado por cliente), la base de clientes del CRM (contactos, sector, historial de interacciones, reclamos y visitas comerciales), la base de facturación y pedidos (fechas, descuentos, medios de pago, devoluciones), la base de inventarios y disponibilidad de productos, y la base de metas y cumplimiento comercial por representante o zona.
 
En cuanto a las bases de datos, las bases de datos internas serían: la base de ventas históricas (volumen, frecuencia y tipo de producto comprado), la     base de facturación y pedidos (monto, fecha, descuentos y devoluciones), la base del CRM (información de contacto, reclamos, visitas comerciales y tipo de cliente) y la base de inventario (disponibilidad y rotación de productos). Las bases de datos externas, de forma simple, incluirían solo indicadores económicos básicos.

* En cuanto a publicaciones, patentes o registros de software: Acá se cubren las tarifas de registro de propiedad intelectual, publicación de artículos en revistas internacionales de acceso abierto y la protección legal de desarrollos de software o biotecnología.

* En cuanto a servicios técnicos: Se requiere contratar laboratorios externos acreditados para realizar pruebas de calidad, validaciones normativas y certificaciones de bioseguridad que no pueden asumirse internamente.

* En cuanto a viajes: No se contemplan viajes, dado que el desarrollo del modelo predictivo no requiere desplazamientos, ya que el trabajo se basa en el análisis de datos y procesamiento computacional.

## Presupuesto de la operación

<img width="500" height="500" alt="CFYCV drawio" src="https://github.com/user-attachments/assets/cf8cac23-20bc-4c7e-90eb-2704b2d97ea3" />

* NOTA: En cuanto a la nube la opción contemplada es conexcol cloud, específicamente el plan PPC de nivel 3.

## Proyección del primer año

<img width="427" height="282" alt="image" src="https://github.com/user-attachments/assets/7def2c44-05ea-44c5-bbcb-02e673eeeacb" />


# Ceremonias

<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/6873fac2-241b-48fe-9217-1635d5fc9ac2" />

<img width="600" height="400" alt="Captura de pantalla 2025-09-29 163034" src="https://github.com/user-attachments/assets/8ad4c13d-a3a1-4667-9c3d-d6868513c2fe" />

# Sección 8: Protocolo de Pruebas de Usabilidad (Planeación)

El propósito de las pruebas de usabilidad es evaluar la facilidad de uso, comprensión y eficiencia de la plataforma predictiva para los usuarios finales —principalmente Gerentes Comerciales y Regionales— antes de su despliegue final.
Estas pruebas permitirán validar si la interfaz es intuitiva, si las funcionalidades principales son entendidas sin asistencia y si la experiencia general satisface las necesidades de los usuarios.

## 1. Participantes

* Perfil: Gerentes Comerciales / Regionales y analistas de ventas.

* Cantidad estimada: 4 a 6 usuarios.

* Nivel técnico: Medio (uso habitual de herramientas analíticas como Excel o Power BI).

## 2. Tareas principales

* Cargar un archivo CSV con datos de compras de clientes.

* Ejecutar el entrenamiento o actualización del modelo de predicción.

* Visualizar el dashboard con los niveles de riesgo (alto, medio, bajo).

* Filtrar los clientes con alto riesgo y analizar su gráfica de evolución de compras.

* Descargar o visualizar un reporte resumen de los resultados.

## 3. Hipótesis

* Los usuarios podrán realizar las tareas sin asistencia en menos de 10 minutos.

* El dashboard y las visualizaciones serán comprendidos sin entrenamiento previo.

* Los niveles de riesgo facilitarán la priorización de clientes y la toma de decisiones.

* El proceso de carga y procesamiento de datos será percibido como claro y rápido.

## 4. Preguntas de investigación

* ¿La interfaz y los indicadores de riesgo son comprendidos correctamente?

* ¿Existen dificultades al cargar los archivos o ejecutar el modelo?

* ¿Las visualizaciones y colores de riesgo ayudan a interpretar los resultados?

* ¿El flujo de interacción es intuitivo para el usuario final?

## 5. Criterios de evaluación

![Criterios de Evaluacion Tabla](https://github.com/user-attachments/assets/497e1927-11e4-439c-877e-4a6d92ff5add)

## 6. Método

Las pruebas serán moderadas, con observador y registro de pantalla.
Duración estimada: 20–30 minutos por participante.
Las métricas se recopilarán en una hoja de observación.
La ejecución de las pruebas está programada para el Sprint 3.
