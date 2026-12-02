# Discord Economy Bot v1.2.0 — "Estabilidad en las Cornisas"

**Fecha:** 2026-12-02  
**Base:** v1.1.0 (SQLite + Logging + CI/CD) + 10 fixes críticos post-lanzamiento

---

## 🎯 Resumen

Versión de **estabilización** tras la migración a SQLite. Corrige bugs críticos en Blackjack, inventario, comandos y persistencia. Elimina slash commands problemáticos y vuelve a comandos de prefijo (%) probados y fiables.

**Estado:** ✅ 17/17 tests pasan · ✅ Ruff/MyPy/PyCompile limpios · ✅ Bot inicia y conecta sin errores

---

## 🐛 Bugs Críticos Corregidos

| Bug | Commit | Impacto |
|-----|--------|---------|
| **Blackjack crashea al terminar partida** | `b8653c8` | `TypeError: add_to_jackpot() got unexpected keyword argument 'acquire_lock'` — FIX: firma de función actualizada |
| **Inventario >1024 chars = crash embed** | `3fd9ff5` | `HTTPException 50035` para usuarios con muchos items — FIX: truncado inteligente con nota "y N más" |
| **Slash commands duplicados + rate limit 429** | `94cccb9` | Discord mostraba comandos repetidos (global + guild) — FIX: revert a solo prefijo (%) |
| **CommandNotFound spam (%r34, %ivy)** | `8d00bbd` | Logs contaminados por comandos inexistentes — FIX: handler silencioso en `on_command_error` |
| **last_loss faltante en usuarios nuevos** | `8d00bbd` | `KeyError` al rebobinar pérdidas — FIX: campo por defecto en `_build_user_dict` |
| **UserDataProxy.setdefault no envuelve dicts anidados** | `8d00bbd` | `inventory`, `buffs`, `stats` no trackeaban cambios — FIX: usa `__setitem__` internamente |
| **Eventos no se mostraban (await faltantes)** | `e43295a` | Loops de eventos silenciosos — FIX: `await` en llamadas DB async |
| **Paradox Chrono no funcionaba** | `91e8915` | Rewind temporal inoperativo — FIX: `_usar_impl`/`_rebobinar_impl` completos |

---

## 🏗️ Base Técnica (heredada de v1.1.0 + reforzada)

- **SQLite + WAL mode** — concurrencia real, ACID, sin corrupción
- **Persistencia atómica** — `UserDataProxy` + dirty tracking + `flush()` por proxy
- **Lock asincrónico global** — `async with db.lock:` protege race conditions
- **Logging estructurado JSON** — RotatingFileHandler, niveles, contexto extra
- **CI/CD GitHub Actions** — Ruff, MyPy, PyTest, build check en cada push
- **Migraciones versionadas** — `schema_version` + migraciones idempotentes (v1, v2)

---

## ⚡ Comandos de Prefijo (%) — 100% Funcionales

### Economía Core
```
%bal [@user]          %work              %deposit <cant|half|all>
%withdraw <cant>      %pay @user <cant>  %rob @user
```

### Timba
```
%coin <cara|cruz> <cant>    %ruleta <rojo|negro|verde> <cant>
%blackjack <cant>           %duelo @user <cant>    %bet @user <cant>
```

### Tienda & Items
```
%tienda               %comprar <item> [cant]    %inv [@user]
%usar <item>          %rebobinar
```

### Lotería
```
%loteria              %ticket <cant>
```

### Ranking & Admin
```
%rank                 %jail @user [min]       %unjail @user
%addmoney @user <cant> [wallet|bank]    %setmoney @user <wallet> [bank]
```

### Easter Eggs & Utilidad
```
%deadlock    %gif <tag>    %kiss @user    %paw
%hop_on_deadlock    %senton @user    %morite @user    %explotar @user    %ping
%hablar <msg> (solo owner, por DM)
```

---

## 🎮 Features Notables (vivas desde v1.1.0)

| Feature | Descripción |
|---------|-------------|
| **Paradox Chrono** | Artefacto 45k almas, rebobina última pérdida (ventana 120s, CD 24h) |
| **ShopView / InventoryView** | UI interactiva con dropdowns, buffs visibles, cooldowns |
| **Gran Pozo Comunitario** | Lotería semanal (domingos 21:00), tickets anti-monopolio (máx 10/user), 1% comisiones casino al pozo |
| **Eventos Barriales** | Soul Drops, Raids, Risk Roulette, Robin Hood (peso dinámico según inactividad del líder) |
| **Duelos PvP + Apuestas** | Reto público, apuestas de tribuna, liquidación automática |
| **Blackjack 21** | Ases dinámicos, natural 3:2, double down, 1% pérdidas al pozo |

---

## 🔧 Configuración (.env)

```bash
# Obligatorias
DISCORD_TOKEN=xxx
OWNER_DISCORD_ID=123456789

# Economía (todas tienen defaults seguros)
CURRENCY_NAME=almas
CURRENCY_SYMBOL=💀
WORK_COOLDOWN=3600
WORK_MIN_REWARD=50
WORK_MAX_REWARD=200
COIN_MULTIPLIER=2
RULETA_PAYOUT_ROJO=2
RULETA_PAYOUT_VERDE=14
BLACKJACK_PAYOUT_NATURAL=1.5
LOTTERY_TICKET_PRICE=2000
LOTTERY_MAX_TICKETS_PER_USER=10
PARADOX_COOLDOWN_SECONDS=86400
PARADOX_REWIND_WINDOW_SECONDS=120
# ... ver .env.example para lista completa
```

---

## 🚀 Despliegue

```bash
# 1. Clonar e instalar
git clone https://github.com/Cruplusplus/Discord-Economy-Bot.git
cd Discord-Economy-Bot
pip install -r requirements.txt

# 2. Configurar
cp .env.example .env
# Editar .env con tu token y OWNER_DISCORD_ID

# 3. Ejecutar
python la_creatura_bot.py

# O en Windows:
rundiscord.bat
```

**Migración automática:** Si existe `stats.json` legacy y la BD está vacía, migra solo al primer inicio (log: "migrando desde JSON legacy").

---

## 📊 Métricas de Calidad

| Métrica | Valor |
|---------|-------|
| Tests unitarios | 17/17 ✅ |
| Ruff (lint + format) | 0 errors ✅ |
| MyPy (type check) | 0 issues ✅ |
| PyCompile | 0 errors ✅ |
| Archivos Python | 16 |
| Cobertura comandos | 23 economy + 10 general |

---

## 🙏 Créditos

**Arquitectura & Core:** Ivy (Deadlock) — Gárgola de Spanish Harlem  
**Desarrollo:** Cruplusplus  
**Inspiración:** Carlos (siempre dice: "un buen artilugio a tiempo vale más que cien mil almas")

---

## 📝 Próximos Pasos (Roadmap)

- [ ] Tabla `transactions` inmutable (auditoría completa)
- [ ] Rate limiting token-bucket por usuario/comando
- [ ] Backup automático diario (`.backup()` SQLite + script)
- [ ] Tests de integración (pytest-asyncio + mocks discord.py)
- [ ] ADRs + diagrama arquitectura Mermaid en `docs/`

---

> *"Las cornisas no esperan a los dormilones. Pero sí cuidan a los suyos."*  
> — Ivy, guardiana de Spanish Harlem