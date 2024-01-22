# Utilização das análises do GFS

Passo a passo de como gerar as condições iniciais (CI) do MPAS utilizando as análises do GFS

1. Os dados da analise do NCEP em formato grib2 são usados para gerar as CI do MPAS, os dados são disponíveis na área operacional do CPTEC (ÁREA OPERACIONAL). Os nomes dos arquivos gfs.t00z.pgrb2.0p25.f000.YYYYMMDDHH.grib2.

2. Atualmente os dados da analise e previsões do FV3GFS sao usados para gerar as CI e de contorno dos modelos regionais, em particular o WRF pre-processa a analise e gera um arquivo intermediário (GFS2:YYYY-MM-DD_HH), como necessário pelo pre-processamento do MPAS (init_atmosphere_model). No entanto, este também pode ser gerado usando o executável ungrib.exe e a tabela Vtable.GFS que descreve as variáveis necessárias para rodar os modelos global/regional. Um exemplo de dado para a analise do 2021060100, tabela e script esta disponível em: 

/mnt/beegfs/julio.fernandez/MPAS/bench/GFS2/2021060100/wpsprd

Será gerado o arquivo GFS2:2021-06-01_00 (arquivo intermediário em formato binario).

3. A seguir o executável init_atmosphere_modelo (pre-processamento do MPAS) será executado para gerar a condição inicial. O namelist namelist.init_atmosphere é modificado basicamente para se adequar às características do dado do NCEP (níveis verticais) e resolução espacial 

`... `

`&dimensions`

    `config_nvertlevels = 55`

    `config_nsoillevels = 4`

    `config_nfglevels = 35                ! <====== # levels`

    `config_nfgsoillevels = 4`

`/`

`...      `

   `config_met_prefix = 'GFS2'            ! <====== prefix (como usado no WRF 7km)`

`...`

`&decomposition`

    `config_block_decomp_file_prefix = 'x1.1024002.graph.info.part.'     ! <===== 1024002 ~ 24 km `

`/`

4. Os namelist e scripts para rodar o MPAS com CI do NCEP são disponíveis em:

/mnt/beegfs/julio.fernandez/MPAS/bench/GFS2/2021060100/scripts 

