# Ciclone subtropical RAONI

Em junho de 2021, um ciclone incomum se desenvolveu próximo à fronteira do Uruguai e do sul do Brasil, inicialmente com características extratropicais e posteriormente passando por uma transição subtropical. Às 12:00 UTC de 29 de junho, a Marinha do Brasil o nomeou como ciclone subtropical Raoni. Para mais informações sobre o caso, consultar:

Reboita, Michelle Simoes et al. From a Shapiro-Keyser extratropical cyclone to the subtropical cyclone Raoni: An unusual winter synoptic situation over the South Atlantic Ocean. Quarterly Journal Of The Royal Meteorological Society. Hoboken: Wiley, v. 148, n. 747, p. 2991-3009, 2022. Disponível em: <http://hdl.handle.net/11449/237680>.

Foram realizadas simulações de até 240 horas de previsão (10 dias) para cada dia do período de simulação, partindo da condição inicial das 00:00 UTC.

**Período da simulação:** 23/06/2021 a 28/06/2021

## Dados do modelo MPAS
Disponíveis em:
/pesq/dados/dmddados/gam/modelos/mpas/CASES/RAONI
O caso foi executado com duas diferentes condições iniciais: ERA5 e GFS. Os respectivos dados são encontrados em:
* ERA5
/pesq/dados/dmddados/gam/modelos/mpas/CASES/RAONI/ERA5
* GFS
/pesq/dados/dmddados/gam/modelos/mpas/CASES/RAONI/GFS

## Dados do modelo SHiELD
Disponíveis em:
/pesq/dados/dmddados/gam/modelos/fv3/CASES/RAONI
O caso foi executado com duas diferentes condições iniciais: ERA5 e GFS. Os respectivos dados são encontrados em:
* ERA5
/pesq/dados/dmddados/gam/modelos/fv3/CASES/RAONI/ERA5
* GFS
/pesq/dados/dmddados/gam/modelos/fv3/CASES/RAONI/GFS



# Ciclone UBÁ

A tempestade subtropical Ubá foi o quarto ciclone a se formar no Oceano Atlântico Sul em 2021. Ubá se originou de uma área de baixa pressão que se formou na costa do Rio de Janeiro e evoluiu para um ciclone subtropical em 10 de dezembro. O ciclone durou dois dias, antes de enfraquecer para uma área de baixa pressão e se dissipar em 13 de dezembro. Juntamente com a Zona de Convergência do Atlântico Sul (ZCAS), Ubá provocou fortes chuvas em Minas Gerais, no Espírito Santo e principalmente na Bahia. A tempestade se tornou o ciclone (sub)tropical mais mortífero do Atlântico Sul, com um número de mortos de 15. Para mais informações sobre o caso, consultar:

https://en.wikipedia.org/wiki/Subtropical_Storm_Ub%C3%A1

Foram realizadas simulações de até 240 horas de previsão (10 dias) para cada dia do período de simulação, partindo da condição inicial das 00:00 UTC.

**Período da simulação:** 05/12/2021 a 09/12/2021

## Dados do modelo MPAS
Disponíveis em:
/pesq/dados/dmddados/gam/modelos/mpas/CASES/BAHIA
O caso foi executado com duas diferentes condições iniciais: ERA5 e GFS. Os respectivos dados são encontrados em:
* ERA5: 
/pesq/dados/dmddados/gam/modelos/mpas/CASES/BAHIA/ERA5
* GFS: 
/pesq/dados/dmddados/gam/modelos/mpas/CASES/BAHIA/GFS


## Dados do modelo SHiELD
Disponíveis em:
/pesq/dados/dmddados/gam/modelos/fv3/CASES/BAHIA
O caso foi executado com duas diferentes condições iniciais: ERA5 e GFS. Os respectivos dados são encontrados em:
* ERA5: 
/pesq/dados/dmddados/gam/modelos/fv3/CASES/BAHIA/ERA5
* GFS: 
/pesq/dados/dmddados/gam/modelos/fv3/CASES/BAHIA/GFS

# Variáveis disponíveis

* olrtoa
* rainc
* rainnc
* refl10cm_max
* refl10cm_1km
* refl10cm_1km_max
* precipw
* u10
* v10
* q2
* t2m
* th2m
* mslp
* relhum_200,250,500,700,850,925hPa
* dewpoint_200,250,500,700,850,925hPa
* temperature_200,250,500,700,850,925hPa
* height_200,250,500,700,850,925hPa
* uzonal_200,250,500,700,850,925hPa
* umeridional_200,250,500,700,850,925hPa
* w_200,250,500,700,850,925hPa
* vorticity_200,250,500,700,850,925hPa
* t_isobaric
* z_isobaric
* meanT_500_300
* cape
* cin
* lcl
* lfc
* srh_0_1km
* srh_0_3km
* uzonal_surface
* uzonal_1km
* uzonal_6km
* umeridional_surface
* umeridional_1km
* umeridional_6km
* temperature_surface
* dewpoint_surface
* updraft_helicity_max
* w_velocity_max
* wind_speed_level1_max
* t_oml
* t_oml_initial
* t_oml_200m_initial
* h_oml
* h_oml_initial
* hu_oml
* hv_oml


# Variáveis disponíveis em ordem alfabética

* cape
* cin
* dewpoint_200,250,500,700,850,925hPa
* dewpoint_surface
* h_oml
* h_oml_initial
* height_200,250,500,700,850,925hPa  Geometric height interpolated to 200, 250, 500, 700, 850, 925 hPa [m]
* hu_oml
* hv_oml
* lcl
* lfc
* meanT_500_300
* mslp  Mean sea-level pressure  [Pa]
* olrtoa  top-of-atmosphere outgoing longwave radiation flux  [W m**-2]
* precipw  precipitable water   [kg m**-2]
* q2  2-meter specific humidity  [kg kg**-1]
* rainc  accumulated convective precipitation  [mm]
* rainnc  accumulated total grid-scale precipitation  [mm]
* refl10cm_1km
* refl10cm_1km_max
* refl10cm_max
* relhum_200,250,500,700,850,925hPa
* srh_0_1km
* srh_0_3km
* t_isobaric
* t_oml
* t_oml_200m_initial
* t_oml_initial
* t2m   2-meter temperature [K]
* temperature_200,250,500,700,850,925hPa  Temperature vertically interpolated to 200, 250, 500, 700, 850, 925 hPa [K]
* temperature_surface
* th2m  2-meter potential temperature  [K]
* u10  10-meter zonal wind  [m s**-1]
* umeridional_1km
* umeridional_200,250,500,700,850,925hPa Reconstructed meridional wind at cell centers, vertically interpolated to 200, 250, 500, 700, 850, 925 hPa [m s**-1]
* umeridional_6km
* umeridional_surface
* updraft_helicity_max
* uzonal_1km
* uzonal_200,250,500,700,850,925hPa Reconstructed zonal wind at cell centers, vertically interpolated to 200, 250, 500, 700, 850, 925 hPa [m s**-1]
* uzonal_6km
* uzonal_surface
* v10  10-meter meridional wind  [m s**-1]
* vorticity_200,250,500,700,850,925hPa
* w_200,250,500,700,850,925hPa
* w_velocity_max
* wind_speed_level1_max
* z_isobaric
