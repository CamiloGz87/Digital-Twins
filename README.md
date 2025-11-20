# Digital-Twins

import numpy as np
import pandas as pd
import matplotlib.pyplot as plt

# =========================================================
# 1. TERRITORIOS Y RURALIDAD
# =========================================================

def construir_territorios():
    """
    Territorios ficticios con ruralidad, población y cobertura PyP.
    """
    territorios = pd.DataFrame({
        "id_terr": ["T1", "T2", "T3", "T4", "T5", "T6"],
        "nombre":  ["C. Norte", "C. Sur", "Mun. A", "Mun. B", "Mun. C", "Zona Alta"],
        "tipo_ruralidad": [
            "Urbano", "Urbano",
            "Rural concentrado", "Rural concentrado",
            "Rural disperso", "Rural disperso"
        ],
        "poblacion": [180000, 150000, 60000, 50000, 30000, 25000],
        "cobertura_pyp": [0.65, 0.55, 0.45, 0.40, 0.30, 0.25]
    })

    mapa_ruralidad = {"Urbano": 0, "Rural concentrado": 1, "Rural disperso": 2}
    territorios["indice_ruralidad"] = territorios["tipo_ruralidad"].map(mapa_ruralidad)

    return territorios

territorios = construir_territorios()

# =========================================================
# 2. RED DE PRESTADORES (CON COSTO Y CAPACIDAD AJUSTADA)
# =========================================================

def construir_prestadores(territorios):
    """
    Para cada territorio definimos prestadores de:
    - GP: primaria
    - ESP: especializada
    - PYP: promoción y prevención
    Capacidad mensual, calidad y costo.
    """
    filas = []
    for _, terr in territorios.iterrows():
        t = terr["id_terr"]
        rur = terr["tipo_ruralidad"]

        # capacidad base por 10.000 hab, ajustada por ruralidad
        factor_rural = 1.0 if rur == "Urbano" else (0.9 if rur == "Rural concentrado" else 0.8)

        # GP
        filas.append({
            "id_ips": f"{t}_GP",
            "territorio": t,
            "servicio": "GP",
            "capacidad_mensual": int((terr["poblacion"] / 10000) * 500 * factor_rural),
            "calidad": 0.82 if rur == "Urbano" else 0.78,
            "costo_promedio": 25000
        })
        # ESP (no todos los territorios rurales tienen especializado)
        if rur == "Urbano" or t in ["T3", "T5"]:
            filas.append({
                "id_ips": f"{t}_ESP",
                "territorio": t,
                "servicio": "ESP",
                "capacidad_mensual": int((terr["poblacion"] / 10000) * (220 if rur == "Urbano" else 130)),
                "calidad": 0.87 if rur == "Urbano" else 0.80,
                "costo_promedio": 60000
            })
        # PYP
        filas.append({
            "id_ips": f"{t}_PYP",
            "territorio": t,
            "servicio": "PYP",
            "capacidad_mensual": int((terr["poblacion"] / 10000) * 400 * factor_rural),
            "calidad": 0.80,
            "costo_promedio": 20000
        })

    return pd.DataFrame(filas)

prestadores = construir_prestadores(territorios)

# =========================================================
# 3. MATRIZ DE TIEMPOS DE VIAJE
# =========================================================

def construir_matriz_tiempo(territorios, seed=42):
    """
    Generamos coordenadas ficticias y calculamos distancias.
    Luego ajustamos el tiempo de viaje por ruralidad.
    """
    np.random.seed(seed)
    coords = np.random.uniform(0, 100, size=(len(territorios), 2))
    territorios = territorios.copy()
    territorios["x"] = coords[:, 0]
    territorios["y"] = coords[:, 1]

    rural_factor = {"Urbano": 1.0, "Rural concentrado": 1.5, "Rural disperso": 2.0}

    n = len(territorios)
    tiempos = np.zeros((n, n))

    for i in range(n):
        for j in range(n):
            dx = territorios.loc[i, "x"] - territorios.loc[j, "x"]
            dy = territorios.loc[i, "y"] - territorios.loc[j, "y"]
            dist = np.sqrt(dx * dx + dy * dy)
            f_i = rural_factor[territorios.loc[i, "tipo_ruralidad"]]
            f_j = rural_factor[territorios.loc[j, "tipo_ruralidad"]]
            tiempos[i, j] = dist * (f_i + f_j) / 2.0   # minutos ficticios

    matriz_tiempo = pd.DataFrame(
        tiempos,
        index=territorios["id_terr"],
        columns=territorios["id_terr"]
    )
    return matriz_tiempo

matriz_tiempo = construir_matriz_tiempo(territorios)

# =========================================================
# 4. DEMANDA MENSUAL AJUSTADA Y RUTAS
# =========================================================

def generar_demanda_mensual(territorios,
                            prestadores,
                            tasa_gp=1.5,
                            tasa_esp_ref_base=0.15,  # proporción de GP que se refiere a ESP
                            tasa_esp_dir=0.45,       # consultas ESP directas
                            tasa_pyp=1.0,
                            alpha_pyp_esp=0.5,
                            beta_pyp_gp=0.15,
                            gamma_calidad_ref=0.3):
    """
    Genera demanda esperada por territorio y servicio.
    - GP: directa (primaria).
    - ESP: Demanda directa + demanda referida desde GP.
    - PYP: contactos faltantes (1 - cobertura).
    PyP ↓ demanda de ESP (alpha_pyp_esp) y ↑ levemente demanda GP (beta_pyp_gp)
    en lógica de pesquisa y control.
    """
    filas = []
    for _, terr in territorios.iterrows():
        terr_id = terr["id_terr"]
        pop = terr["poblacion"]
        r = terr["indice_ruralidad"]
        cov_pyp = terr["cobertura_pyp"]

        # factores por ruralidad (más rural → mayor utilización relativa local)
        f_gp = 1.0 + 0.10 * r
        f_esp = 1.0 + 0.05 * r

        # 1. GP y PYP
        base_gp = (pop / 100.0) * tasa_gp * f_gp
        demanda_gp = base_gp * (1 + beta_pyp_gp * cov_pyp)

        base_pyp = (pop / 100.0) * tasa_pyp
        demanda_pyp = base_pyp * (1 - cov_pyp)

        # 2. ESP - Demanda Directa
        demanda_esp_directa = ((pop / 100.0) * tasa_esp_dir * f_esp) * (1 - alpha_pyp_esp * cov_pyp)

        # 3. ESP - Demanda Referida desde GP (modulada por calidad de GP local)
        mask_gp_loc = (prestadores['territorio'] == terr_id) & (prestadores['servicio'] == 'GP')
        if mask_gp_loc.any():
            q_gp_local = prestadores.loc[mask_gp_loc, 'calidad'].iloc[0]
        else:
            q_gp_local = 0.8

        tasa_ref_ajustada = tasa_esp_ref_base * (1 + gamma_calidad_ref * q_gp_local)
        demanda_esp_referida = demanda_gp * tasa_ref_ajustada

        filas += [
            {"territorio": terr_id, "servicio": "GP",  "demanda_esperada": demanda_gp,        "ruta": "Directa"},
            {"territorio": terr_id, "servicio": "ESP", "demanda_esperada": demanda_esp_directa, "ruta": "Directa"},
            {"territorio": terr_id, "servicio": "ESP", "demanda_esperada": demanda_esp_referida, "ruta": "Referida"},
            {"territorio": terr_id, "servicio": "PYP", "demanda_esperada": demanda_pyp,       "ruta": "Directa"}
        ]

    return pd.DataFrame(filas)

demanda_base = generar_demanda_mensual(territorios, prestadores)

# =========================================================
# 5. ASIGNACIÓN DE DEMANDA A PRESTADORES (CON COSTO)
# =========================================================

def asignar_demanda(prestadores, territorios, matriz_tiempo,
                    demanda_df,
                    w_tiempo=0.4, w_calidad=0.3, w_ocup=0.3,
                    costo_sin_capacidad=150000,
                    seed=None):
    """
    Direcciona cada paciente a una IPS y calcula costos.
    Si no hay capacidad, se contabiliza como 'SIN_CAPACIDAD' con costo de oportunidad.
    """
    if seed is not None:
        np.random.seed(seed)

    prest_costo = prestadores.set_index("id_ips")[["costo_promedio", "territorio"]].to_dict('index')
    ocupacion = {pid: 0 for pid in prestadores["id_ips"]}
    registros = []

    demanda_df = demanda_df.copy()
    demanda_df["demanda_real"] = np.random.poisson(demanda_df["demanda_esperada"].values)

    for _, dem in demanda_df.iterrows():
        terr_origen = dem["territorio"]
        servicio = dem["servicio"]
        ruta = dem["ruta"]
        n_pac = int(dem["demanda_real"])

        for _ in range(n_pac):
            candidatos = prestadores[prestadores["servicio"] == servicio].copy()
            if candidatos.empty:
                continue

            tiempos = np.array([
                matriz_tiempo.loc[terr_origen, terr_dest]
                for terr_dest in candidatos["territorio"]
            ])
            tiempos_norm = tiempos / (tiempos.max() if tiempos.max() > 0 else 1)

            occ_ratio = np.array([
                ocupacion[pid] / cap if cap > 0 else 1.0
                for pid, cap in zip(candidatos["id_ips"], candidatos["capacidad_mensual"])
            ])

            score = (
                w_tiempo * tiempos_norm +
                w_calidad * (1 - candidatos["calidad"].values) +
                w_ocup * occ_ratio
            )

            idx = score.argmin()
            row = candidatos.iloc[idx]
            pid = row["id_ips"]

            if ocupacion[pid] < row["capacidad_mensual"]:
                ocupacion[pid] += 1
                registros.append({
                    "territorio_origen": terr_origen,
                    "servicio": servicio,
                    "ruta": ruta,
                    "ips_destino": pid,
                    "territorio_destino": row["territorio"],
                    "tiempo_viaje": tiempos[idx],
                    "costo_atencion": prest_costo[pid]["costo_promedio"],
                    "sin_capacidad": 0
                })
            else:
                registros.append({
                    "territorio_origen": terr_origen,
                    "servicio": servicio,
                    "ruta": ruta,
                    "ips_destino": "SIN_CAPACIDAD",
                    "territorio_destino": None,
                    "tiempo_viaje": np.nan,
                    "costo_atencion": costo_sin_capacidad,
                    "sin_capacidad": 1
                })

    asignaciones = pd.DataFrame(registros)
    return asignaciones, ocupacion, demanda_df

# =========================================================
# 6. SIMULACIÓN DE ESCENARIO MENSUAL (CON COSTOS)
# =========================================================

def simular_escenario_mensual(territorios, prestadores, matriz_tiempo,
                              descripcion="Base", seed=123):
    demanda = generar_demanda_mensual(territorios, prestadores)
    asign, ocup, dem_real = asignar_demanda(
        prestadores, territorios, matriz_tiempo, demanda, seed=seed
    )

    total = len(asign)
    sin_cap = asign["sin_capacidad"].sum()
    porc_sin = sin_cap / total if total > 0 else 0

    costo_total = asign["costo_atencion"].sum()
    costo_atendido = asign.loc[asign["sin_capacidad"] == 0, "costo_atencion"].sum()
    costo_no_atendido = asign.loc[asign["sin_capacidad"] == 1, "costo_atencion"].sum()

    resumen_global = {
        "escenario": descripcion,
        "total_pacientes": total,
        "sin_capacidad": sin_cap,
        "porc_sin_capacidad": porc_sin,
        "tiempo_promedio": asign.loc[asign["sin_capacidad"] == 0, "tiempo_viaje"].mean(),
        "costo_total_simulacion": costo_total,
        "costo_atendido": costo_atendido,
        "costo_no_atendido_oportunidad": costo_no_atendido
    }

    # resumen por ruralidad de origen
    terr_rur = territorios[["id_terr", "tipo_ruralidad"]].rename(columns={"id_terr": "territorio_origen"})
    asign_rur = asign.merge(terr_rur, on="territorio_origen", how="left")

    resumen_ruralidad = (
        asign_rur
        .groupby("tipo_ruralidad")
        .agg(
            pacientes=("sin_capacidad", "size"),
            sin_capacidad=("sin_capacidad", "sum"),
            tiempo_promedio=("tiempo_viaje", "mean"),
            costo_total=("costo_atencion", "sum")
        )
        .assign(porc_sin_cap=lambda d: d["sin_capacidad"] / d["pacientes"])
        .reset_index()
    )

    return resumen_global, resumen_ruralidad, asign, dem_real

# =========================================================
# 7. ESCENARIO BASE vs ESCENARIO PyP FORTALECIDO EN RURAL
# =========================================================

print("--- Ejecutando Simulación ---")

# Escenario base
resumen_base, rur_base, asign_base, dem_base = simular_escenario_mensual(
    territorios, prestadores, matriz_tiempo, descripcion="Base"
)

print("\n## 📊 RESUMEN GLOBAL - BASE")
print(pd.Series(resumen_base).to_frame().T.round(2), "\n")
print("## 🗺️ RESUMEN POR RURALIDAD - BASE")
print(rur_base.round(2), "\n")

# Escenario mejorado: se fortalece PyP en territorios rurales
territorios_pyp = territorios.copy()
mask_rural = territorios_pyp["tipo_ruralidad"] != "Urbano"
territorios_pyp.loc[mask_rural, "cobertura_pyp"] = (
    territorios_pyp.loc[mask_rural, "cobertura_pyp"] + 0.3
).clip(upper=0.9)

resumen_pyp, rur_pyp, asign_pyp, dem_pyp = simular_escenario_mensual(
    territorios_pyp, prestadores, matriz_tiempo, descripcion="PyP rural +30%", seed=456
)

print("\n## 📈 RESUMEN GLOBAL - PyP RURAL +30%")
print(pd.Series(resumen_pyp).to_frame().T.round(2), "\n")
print("## 🗺️ RESUMEN POR RURALIDAD - PyP RURAL +30%")
print(rur_pyp.round(2), "\n")

# =========================================================
# 8. TABLAS COMPARATIVAS Y GRÁFICOS
# =========================================================

# ---- 8.1 Comparación global de escenarios ----
global_comp = pd.DataFrame([resumen_base, resumen_pyp])

global_comp["porc_sin_capacidad"] = (global_comp["porc_sin_capacidad"] * 100).round(2)
global_comp["tiempo_promedio"] = global_comp["tiempo_promedio"].round(2)
global_comp["costo_total_millones"] = (global_comp["costo_total_simulacion"] / 1e6).round(1)

cols_mostrar = [
    "escenario",
    "total_pacientes",
    "porc_sin_capacidad",
    "tiempo_promedio",
    "costo_total_millones"
]

print("\n### Comparación global de escenarios")
print(global_comp[cols_mostrar].to_string(index=False))

# ---- 8.2 Comparación por ruralidad ----
rur_comp = rur_base.merge(
    rur_pyp,
    on="tipo_ruralidad",
    suffixes=("_base", "_pyp")
)

for col in ["tiempo_promedio_base", "tiempo_promedio_pyp"]:
    rur_comp[col] = rur_comp[col].round(2)

rur_comp["delta_pacientes"] = rur_comp["pacientes_pyp"] - rur_comp["pacientes_base"]
rur_comp["delta_tiempo"] = (rur_comp["tiempo_promedio_pyp"] - rur_comp["tiempo_promedio_base"]).round(2)
rur_comp["delta_costo"] = ((rur_comp["costo_total_pyp"] - rur_comp["costo_total_base"]) / 1e6).round(1)

cols_rur = [
    "tipo_ruralidad",
    "pacientes_base", "pacientes_pyp", "delta_pacientes",
    "tiempo_promedio_base", "tiempo_promedio_pyp", "delta_tiempo",
    "costo_total_base", "costo_total_pyp", "delta_costo"
]

print("\n### Comparación por ruralidad")
print(rur_comp[cols_rur].to_string(index=False))

# ---- 8.3 Gráfico: costo total por escenario ----
plt.figure(figsize=(6, 4))
plt.bar(global_comp["escenario"], global_comp["costo_total_millones"])
plt.ylabel("Costo total (millones)")
plt.title("Costo total simulado por escenario")
plt.tight_layout()
plt.show()

# ---- 8.4 Gráfico: pacientes por ruralidad ----
plt.figure(figsize=(8, 5))
x = np.arange(len(rur_comp))
width = 0.35
plt.bar(x - width/2, rur_comp["pacientes_base"], width, label="Base")
plt.bar(x + width/2, rur_comp["pacientes_pyp"], width, label="PyP rural +30%")
plt.xticks(x, rur_comp["tipo_ruralidad"], rotation=15)
plt.ylabel("Pacientes/mes")
plt.title("Pacientes simulados por ruralidad\nantes vs después de fortalecer PyP")
plt.legend()
plt.tight_layout()
plt.show()

# ---- 8.5 Gráfico: tiempo promedio por ruralidad ----
plt.figure(figsize=(8, 5))
plt.plot(rur_comp["tipo_ruralidad"], rur_comp["tiempo_promedio_base"],
         marker="o", label="Base")
plt.plot(rur_comp["tipo_ruralidad"], rur_comp["tiempo_promedio_pyp"],
         marker="o", label="PyP rural +30%")
plt.ylabel("Tiempo promedio de viaje (min)")
plt.title("Tiempo promedio de acceso por ruralidad")
plt.legend()
plt.tight_layout()
plt.show()
