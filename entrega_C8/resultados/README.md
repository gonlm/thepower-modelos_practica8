# Práctica 8 · Análisis de resultados

## Objetivo y metodología

Se evaluó el efecto del ajuste supervisado de Gemini en la clasificación de incidencias de soporte y se comparó con Qwen y Claude. Se utilizaron los mismos 30 casos de test en las seis condiciones, separados de los 240 ejemplos de entrenamiento y los 30 de validación. Los resultados de Qwen se reutilizaron de la práctica 7.

## Calidad y latencia

| Condición | JSON válido | Esquema válido | Categoría | Prioridad | Ambas | Latencia mediana |
|---|---:|---:|---:|---:|---:|---:|
| Qwen base | 100 % | 96,67 % | 46,67 % | 23,33 % | 10 % | 2,85 s |
| Qwen few-shot | 100 % | 90 % | 50 % | 63,33 % | 33,33 % | 2,82 s |
| Qwen LoRA | 100 % | 100 % | 86,67 % | 96,67 % | 86,67 % | 2,97 s |
| Gemini base | 100 % | 100 % | 83,33 % | 100 % | 83,33 % | 1,95 s |
| Gemini ajustado | 100 % | 100 % | 83,33 % | 100 % | 83,33 % | 1,70 s |
| Claude Haiku | 100 % | 100 % | 80 % | 100 % | 80 % | 0,94 s |

Todas las condiciones generaron JSON sintácticamente válido. Qwen base y few-shot cumplieron el esquema en 29 y 27 casos, respectivamente. La validez sintáctica no garantiza el cumplimiento del esquema.

Gemini obtuvo 25 aciertos de categoría y 30 de prioridad antes y después del ajuste. Los resultados agregados no muestran una mejora de clasificación. El modelo ajustado tuvo menor latencia mediana en esta ejecución, sin que ello demuestre que el ajuste sea la causa.

Qwen LoRA mejoró los aciertos simultáneos de 3 a 26 sobre 30 respecto a Qwen base. Claude obtuvo 24 aciertos simultáneos y la menor latencia mediana observada.

## Consumo y costes

| Condición | Tokens entrada | Tokens salida | Total | Media por caso |
|---|---:|---:|---:|---:|
| Gemini base | 6.745 | 1.790 | 8.535 | 284,50 |
| Gemini ajustado | 6.745 | 1.007 | 7.752 | 258,40 |
| Claude Haiku | 22.263 | 2.062 | 24.325 | 810,83 |

### Costes de Google Cloud

Se consultó el informe de facturación de Google Cloud del proyecto, agrupado por SKU.

El coste registrado del ajuste de Gemini fue de 0,329360 €. Los costes de inferencia fueron de 0,004522 € para Gemini base y 0,004954 € para Gemini ajustado. Cloud Storage registró un coste de 0 € en el informe.

El coste total del proyecto durante el período fue de 0,338836 €, equivalente a aproximadamente 0,34 €.

Aunque el modelo ajustado generó menos tokens en los 30 casos de test, su coste de inferencia registrado durante diciembre fue ligeramente superior. Esto se explica en parte porque Google Cloud aplica una tarifa 1,5 veces mayor al modelo ajustado de Gemini 3.1 Flash Lite cuando se utiliza en ubicaciones distintas de global, como eu.

En esta muestra, Gemini ajustado generó un 43,74 % menos de tokens de salida y consumió un 9,17 % menos de tokens totales que Gemini base. Claude utilizó un prompt con ejemplos; las diferencias de tokenización también limitan la comparación directa.

El coste estimado de las 30 consultas de Claude fue de 0,0032573 USD según las tarifas configuradas en el evaluador. No equivale a una factura.

## Conclusión

Qwen LoRA obtuvo la mayor precisión simultánea de esta muestra (% de aciertos en la clasificación de la categoría y la prioridad, sobre el total de casos del test). Para una aplicación que ya utilice Google Cloud, probablemente tendría sentido usar Gemini base dado que el ajusto no aportó una mejora notable sobre la precisión agregada (% aciertos sobre categoría, priodidad y "ambas", sobre el total de casos del test) y, además, añade costes y gestiones potenciales.

Qwen LoRA obtuvo el mayor número de casos con categoría y prioridad correctas, con 26 aciertos de 30, frente a los 25 de Gemini base y ajustado. Para una aplicación que ya utilice Google Cloud, elegiría inicialmente Gemini base, ya que el ajuste mantuvo los mismos porcentajes de acierto en categoría (83,33 %), prioridad (100 %) y ambas etiquetas (83,33 %), y el modelo ajustado supone costes y tareas de gestión adicionales.

Los datos de test no se utilizaron para ajustar el modelo. Los archivos originales y el informe se conservan en esta carpeta y en `informe/`.
