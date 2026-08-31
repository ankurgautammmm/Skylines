# Metropole: City Evolution

**Metropole: City Evolution** is an original AAA-scale city-building and urban simulation concept. The player acts as mayor and chief planner, growing an undeveloped region from a small village into a living metropolitan area driven by interconnected simulation systems.

The project is intentionally designed as an original IP. All maps, buildings, vehicles, UI, audio, art, animation, and other creative assets must be independently created and legally distinct from existing commercial games.

## Core Vision

The city is a living simulation rather than a static collection of buildings. Population growth, zoning, traffic, utilities, public services, taxes, citizen happiness, migration, land value, and economy all influence each other continuously.

Example simulation chain:

1. Population growth increases housing demand.
2. Housing demand creates new neighborhoods and commute routes.
3. More travel increases road congestion and public transport demand.
4. More residents increase electricity, water, sewage, garbage, healthcare, education, police, and fire-service needs.
5. Higher service demand increases public expenses.
6. Budget and tax decisions affect happiness, migration, wealth, and business success.

## World and Terrain

The game world supports large editable 3D regions with mountains, hills, valleys, rivers, lakes, oceans, islands, forests, beaches, farmland, rural areas, and natural resources.

Planned terrain tools include raising, lowering, smoothing, flattening, slope shaping, cliff creation, water manipulation, canals, bridges, and tunnels. Multiple procedural map types should provide replayable starting regions.

## High-End Real-Time Graphics

The rendering target is visually impressive gameplay, not just screenshots. The graphics architecture should support:

- Physically based rendering materials
- High-resolution textures
- HDR rendering
- Real-time lighting
- Global illumination where supported
- Ambient occlusion and contact shadows
- Screen-space and high-quality reflections
- Volumetric lighting and fog
- Atmospheric scattering
- Realistic water rendering
- Temporal anti-aliasing
- Depth of field and dynamic exposure

Graphics must remain responsive while simulation continues to run.

## Dynamic Time, Weather, and Seasons

A complete 24-hour cycle drives sunlight, shadows, atmospheric haze, building occupancy lighting, streetlights, traffic lights, vehicle headlights, shop signs, and public transportation lighting.

Weather includes sunny, cloudy, rain, heavy rain, storms, fog, snow, and heat waves. Weather and seasons affect traffic, electricity demand, water consumption, citizen behavior, public transport, emergency services, visibility, road conditions, vegetation, lighting, clothing, and energy consumption.

## City Construction Systems

### Roads

The road editor supports small roads, medium roads, large roads, one-way roads, highways, ramps, roundabouts, pedestrian roads, service roads, bridges, and tunnels.

Players can create straight, curved, and freeform roads with snapping, upgrades, lane configuration, traffic direction, elevation, hierarchy, and terrain adaptation.

### Zoning

Zoning categories include:

- Residential: low density, medium density, high density, luxury housing
- Commercial: local businesses, shopping districts, offices, entertainment
- Industrial: general industry, manufacturing, warehouses
- Specialized industry: agriculture, forestry, mining, technology, tourism

Development depends on demand, land value, education, wealth, accessibility, taxes, pollution, and nearby services.

### Building Lifecycle

Buildings can be constructed, occupied, upgraded, declined, abandoned, renovated, and demolished according to city conditions.

## Citizens and Society

Citizens are simulated individuals with names, ages, households, education, occupations, income, residence, workplace, health, happiness, wealth, needs, and travel preferences.

Citizens can find homes and jobs, commute, attend school, shop, eat, visit parks and hospitals, use public transport, move homes, change jobs, retire, age, and die.

Life stages include child, teenager, adult, and elderly. Birth, education, employment, household formation, retirement, death, and demographic change influence long-term city planning.

Social behaviors include families shopping together, students traveling to school, workers commuting, friends walking together, people exercising, citizens sitting in parks, riders waiting for buses, and crowds attending events.

## Traffic and Transportation

Traffic AI supports routing, lane following, lane changes, traffic-light behavior, collision avoidance, parking, garages, accidents, road closures, and emergency-vehicle response.

Traffic changes based on population, employment, time of day, weather, road capacity, public transportation, and city design.

Public transport includes buses, trams, metro, trains, ferries, taxis, and regional transport. Players create routes, stops, stations, depots, and transfer hubs. Citizens choose transport by cost, distance, travel time, and convenience.

## Infrastructure and Services

The infrastructure simulation includes electricity, water, sewage, garbage, healthcare, education, police, fire, and emergency services.

Each network or service has capacity limits, coverage, vehicles where applicable, response times, operating costs, and citywide effects. Failures such as blackouts, untreated sewage, garbage buildup, crime spikes, illness, fires, and emergency delays should feed back into land value, happiness, economy, and migration.

## Economy, Industry, and Land Value

The dynamic economy tracks city income, expenses, taxes, employment, unemployment, citizen income, business profitability, land value, imports, exports, production, and consumption.

Supply chains follow this structure:

**Resource → Processing → Manufacturing → Warehouse → Commercial → Consumer**

Land value is calculated from education, parks, healthcare, crime, pollution, noise, transportation, services, entertainment, accessibility, and wealth.

## Districts, Policies, Parks, and Tourism

Players can draw custom districts with names, boundaries, taxes, policies, services, zoning, population, employment, and statistics. Districts should naturally develop distinct identities.

Policies affect taxes, transportation, education, healthcare, industry, recycling, parking, energy, environment, and tourism. Every policy needs meaningful advantages and disadvantages.

Parks, recreation, entertainment districts, beaches, tourist attractions, hotels, and transport access influence happiness, land value, city reputation, tourism, and population growth.

## Disasters and Emergency Response

Disasters include floods, fires, earthquakes, tornadoes, storms, and industrial accidents. The simulation should include preparation, mitigation, dispatching, evacuation, recovery, and long-term economic and demographic consequences.

## Information Overlays and Cameras

Visualization overlays provide heatmaps, graphs, and statistics for traffic, electricity, water, sewage, garbage, crime, fire coverage, healthcare, education, pollution, noise, land value, happiness, employment, population, transportation, and tourism.

Camera modes include free camera, zoom, rotation, street-level camera, citizen follow, vehicle follow, public-transport follow, and cinematic camera with optional depth of field, motion blur, dynamic exposure, focus, and smooth movement.

## Graphics and Performance Settings

Graphics presets include Low, Medium, High, Ultra, and Cinematic. Individual settings cover resolution, textures, shadows, lighting, reflections, ambient occlusion, anti-aliasing, view distance, vegetation, citizen density, traffic density, volumetrics, water, global illumination, motion blur, and depth of field.

Large-city performance relies on multithreaded simulation, entity-component architecture, simulation LOD, GPU instancing, object pooling, efficient pathfinding, spatial partitioning, occlusion culling, frustum culling, HLOD, asset streaming, texture streaming, and memory management.

## Progression, Saves, and Modding

City milestones unlock buildings, roads, services, policies, transportation, technologies, and district features based on population, economy, infrastructure, education, healthcare, transportation, and reputation.

Simulation speeds include pause, normal, fast, and very fast. All systems must synchronize with simulation time.

The save system supports multiple slots, autosave, manual save, large-city saves, recovery, and persistent simulation state.

The architecture should prepare for modding support for buildings, roads, vehicles, maps, assets, policies, simulation parameters, and UI extensions through a documented API where technically feasible.

## Development Roadmap

1. **Foundation:** terrain, camera, road tools, basic zoning, basic buildings.
2. **Simulation:** citizens, households, jobs, traffic, basic economy.
3. **Infrastructure:** electricity, water, sewage, garbage, healthcare, education.
4. **City Services:** police, fire, emergency services, public transportation.
5. **Advanced Systems:** industry, supply chains, land value, districts, policies, tourism.
6. **World:** weather, seasons, disasters, terrain systems, natural resources.
7. **Advanced Citizens:** life cycles, households, social behavior, detailed commuting, economic behavior, migration.
8. **High-End Graphics:** PBR, global illumination, advanced shadows, reflections, volumetrics, vegetation, water, weather visuals, cinematic camera.
9. **Large-City Optimization:** CPU, GPU, RAM, simulation, pathfinding, rendering, streaming.
10. **Polish:** final UI, audio, accessibility, tutorials, effects, visual polish, performance testing, save/load testing.

## Final Quality Target

The finished game should feel like a living metropolitan simulation. Close views reveal citizens, storefronts, vehicles, road markings, lights, street furniture, transit, and construction activity. Regional views reveal networks, districts, industrial areas, transit systems, natural features, and the overall structure of the city.

Every major player decision should have visible and systemic consequences across the simulation.
