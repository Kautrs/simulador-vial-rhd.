# Simulador Cinemático y Biomecánico Vial: RHD vs. LHD

Motor de simulación física en JavaScript puro (ES5, sin dependencias externas) desarrollado para evaluar empíricamente la superioridad ergonómica y geométrica de la circulación por la izquierda con volante a la derecha (RHD) frente al estándar tradicional (LHD).

* **[Abrir Simulador Interactivo en Vivo](https://kautrs.github.io/simulador-vial-rhd./)**
* **[Ver Dataset Crudo (N = 500 Maniobras Pareadas en .CSV)](./datos_monte_carlo_N500.csv)**

## Modelos Implementados
1. **Dinámica Vehicular:** Modelo Cinemático de Bicicleta (ángulo de dirección, guiñada y aceleración lateral).
2. **Óptica Geométrica:** Raycasting de visibilidad frontal + cálculo de umbra binocular del Pilar A (`IPD = 63 mm`).
3. **Fotometría Nocturna:** Ecuación de velamiento por deslumbramiento de Holladay-Stiles.
4. **Biomecánica:** Leyes de Hick-Hyman y Fitts (lateralidad 88% diestros y dominancia ocular) + curva logística de fatalidad de Nilsson-Wramborg.
