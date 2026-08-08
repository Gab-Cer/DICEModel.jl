# Tarea técnica DICEModel

---
## 1. Clonar repositorio DICEModel.jl

```julia
using Pkg
```

# 2. Paquete para graficar 

```julia
Pkg.activate(@__DIR__)
Pkg.add(["DICEModel", "Plots", "JuMP"]) # run only once, then comment out
```

# 3. Cargar paquete DICEModel

```julia
using DICEModel
using Plots
using JuMP
```

# 4. Función auxiliar para extraer datos 
Dada la diferencia en el formato de datos, esta función ayuda a detectar el formato de cada resultado y extrae los números finales de manera automática antes de graficar.

```julia
function obtener_vector(res, simbolo::Symbol)
    # 1. Si la propiedad existe directamente como vector/arreglo
    if hasproperty(res, simbolo)
        val = getproperty(res, simbolo)
        return val isa AbstractArray ? val : value.(val)
    # 2. Si viene dentro del modelo de optimización m
    elseif hasproperty(res, :m) && haskey(res.m, simbolo)
        return value.(res.m[simbolo])
    # 3. Si el objeto contiene un campo 'model'
    elseif hasproperty(res, :model) && haskey(res.model, simbolo)
        return value.(res.model[simbolo])
    else
        error("No se pudo encontrar la variable $simbolo en el resultado")
    end
end
```

# 5. Correr escenarios 
- Escenario base

```julia
res_base = run_dice_scenario("base")
```

# 5.1. Escenarios modificados 
- Escenario París Extendido
Modificación de la trayectoria de control de emisiones para simular una tasa creciente de mitigación conforme al Acuerdo de París. 

```julia
tidx = 1:81
miuup = @. min(0.09 + 0.06*(tidx-1) - 0.01*max(0, tidx-5), 1.00)
res_parisext = run_dice(miuup = miuup)
```

- Escenario Restricción de Temperatura (2.6 °C)
Ajuste del parámetro del límite de temperatura en DICEParameters () restringiendo la temperatura máxima a 2.6 ° C.

```julia
p = DICEParameters()
p.l_temp .= 2.6
res_modified = run_dice(p)
```

# 6. Extraer vectores
Para realizar el procesamiento y estandarización de los datos, extrayendo las series de tiempo numéricas para las emisiones de CO₂ (:ECO2) y la temperatura atmosférica ( :TATM) de cada uno de los tres escenarios simulados.

```julia
eco2_base  = obtener_vector(res_base, :ECO2)
eco2_paris = obtener_vector(res_parisext, :ECO2)
eco2_mod   = obtener_vector(res_modified, :ECO2)

tatm_base  = obtener_vector(res_base, :TATM)
tatm_paris = obtener_vector(res_parisext, :TATM)
tatm_mod   = obtener_vector(res_modified, :TATM)
```

# 7. Graficar
- Gráfica de Emisiones de CO₂

```julia
plot(
    eco2_base[1:11],
    ylim = (0, 70),
    title = "Emisiones de CO₂",
    ylabel = "GtCO₂/año",
    xlabel = "Periodo",
    label = "Base",
    color = :goldenrod3,
    markershape = :circle,
    markercolor = :goldenrod3
)

plot!(
    eco2_paris[1:11],
    label = "Modelo modificado",
    color = :blue,
    linestyle = :dash
)

plot!(
    eco2_mod[1:11],
    label = "Restricciones TATM < 2.6°C",
    color = :red,
    markershape = :cross,
    markercolor = :red
)

savefig("grafica_emisiones.png")
```

- Gráfica de Temperatura Atmosférica

```julia
plot(
    tatm_base[1:11],
    ylim = (0, 4),
    title = "Temperatura atmosférica",
    ylabel = "Temperatura (°C)",
    xlabel = "Periodo",
    label = "Base",
    color = :goldenrod3,
    markershape = :circle,
    markercolor = :goldenrod3
)

plot!(
    tatm_paris[1:11],
    label = "Modelo modificado",
    color = :blue,
    linestyle = :dash
)

plot!(
    tatm_mod[1:11],
    label = "Restricciones TATM < 2.6°C",
    color = :red,
    markershape = :cross,
    markercolor = :red
)

savefig("grafica_temperatura.png")
```

  





