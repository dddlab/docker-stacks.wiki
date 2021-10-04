# Build manifest for image: rstudio:5e88d1f3b996

## Build Info

* Build datetime: 2021-10-04T03:13:39Z
* Docker image: dddlab/rstudio:5e88d1f3b996
* Docker image size: 3.98GB
* Git commit SHA: [5e88d1f3b996eb989a014074d13ad9c9ff39752d](https://github.com/jupyter/docker-stacks/commit/5e88d1f3b996eb989a014074d13ad9c9ff39752d)
* Git commit message:
```
rebuild
```

## Python Packages

```
Python 3.9.6
```

```

     active environment : None
       user config file : /home/jovyan/.condarc
 populated config files : /opt/conda/.condarc
          conda version : 4.10.3
    conda-build version : not installed
         python version : 3.9.6.final.0
       virtual packages : __linux=5.8.0=0
                          __glibc=2.31=0
                          __unix=0=0
                          __archspec=1=x86_64
       base environment : /opt/conda  (writable)
      conda av data dir : /opt/conda/etc/conda
  conda av metadata url : None
           channel URLs : https://conda.anaconda.org/conda-forge/linux-64
                          https://conda.anaconda.org/conda-forge/noarch
          package cache : /opt/conda/pkgs
                          /home/jovyan/.conda/pkgs
       envs directories : /opt/conda/envs
                          /home/jovyan/.conda/envs
               platform : linux-64
             user-agent : conda/4.10.3 requests/2.26.0 CPython/3.9.6 Linux/5.8.0-1042-azure ubuntu/20.04.2 glibc/2.31
                UID:GID : 1000:100
             netrc file : None
           offline mode : False
```

```
# packages in environment at /opt/conda:
#
# Name                    Version                   Build  Channel
_libgcc_mutex             0.1                 conda_forge    conda-forge
_openmp_mutex             4.5                       1_gnu    conda-forge
_r-mutex                  1.0.1               anacondar_1    conda-forge
aiohttp                   3.7.4.post0              pypi_0    pypi
alembic                   1.6.5              pyhd8ed1ab_0    conda-forge
anyio                     3.3.0            py39hf3d152e_0    conda-forge
argon2-cffi               20.1.0           py39h3811e60_2    conda-forge
async-timeout             3.0.1                    pypi_0    pypi
async_generator           1.10                       py_0    conda-forge
attrs                     21.2.0             pyhd8ed1ab_0    conda-forge
babel                     2.9.1              pyh44b312d_0    conda-forge
backcall                  0.2.0              pyh9f0ad1d_0    conda-forge
backports                 1.0                        py_2    conda-forge
backports.functools_lru_cache 1.6.4              pyhd8ed1ab_0    conda-forge
binutils_impl_linux-64    2.36.1               h193b22a_2    conda-forge
binutils_linux-64         2.36                 hf3e587d_1    conda-forge
bleach                    4.0.0              pyhd8ed1ab_0    conda-forge
blinker                   1.4                        py_1    conda-forge
brotlipy                  0.7.0           py39h3811e60_1001    conda-forge
bwidget                   1.9.14               ha770c72_0    conda-forge
bzip2                     1.0.8                h7f98852_4    conda-forge
c-ares                    1.17.2               h7f98852_0    conda-forge
ca-certificates           2021.5.30            ha878542_0    conda-forge
cairo                     1.16.0            h6cf1ce9_1008    conda-forge
certifi                   2021.5.30        py39hf3d152e_0    conda-forge
certipy                   0.1.3                      py_0    conda-forge
cffi                      1.14.6           py39he32792d_0    conda-forge
chardet                   4.0.0            py39hf3d152e_1    conda-forge
charset-normalizer        2.0.0              pyhd8ed1ab_0    conda-forge
colorama                  0.4.4              pyh9f0ad1d_0    conda-forge
conda                     4.10.3           py39hf3d152e_0    conda-forge
conda-package-handling    1.7.3            py39h3811e60_0    conda-forge
configurable-http-proxy   4.5.0           node14_hfc12e6c_0    conda-forge
cryptography              3.4.7            py39hbca0aa6_0    conda-forge
curl                      7.78.0               hea6ffbf_0    conda-forge
debugpy                   1.4.1            py39he80948d_0    conda-forge
decorator                 5.0.9              pyhd8ed1ab_0    conda-forge
defusedxml                0.7.1              pyhd8ed1ab_0    conda-forge
entrypoints               0.3             pyhd8ed1ab_1003    conda-forge
font-ttf-dejavu-sans-mono 2.37                 hab24e00_0    conda-forge
font-ttf-inconsolata      3.000                h77eed37_0    conda-forge
font-ttf-source-code-pro  2.038                h77eed37_0    conda-forge
font-ttf-ubuntu           0.83                 hab24e00_0    conda-forge
fontconfig                2.13.1            hba837de_1005    conda-forge
fonts-conda-ecosystem     1                             0    conda-forge
fonts-conda-forge         1                             0    conda-forge
freetype                  2.10.4               h0708190_1    conda-forge
fribidi                   1.0.10               h36c2ea0_0    conda-forge
gcc_impl_linux-64         9.4.0                h03d3576_9    conda-forge
gcc_linux-64              9.4.0                h391b98a_1    conda-forge
gettext                   0.19.8.1          h0b5b191_1005    conda-forge
gfortran_impl_linux-64    9.4.0                h0003116_9    conda-forge
gfortran_linux-64         9.4.0                hf0ab688_1    conda-forge
gitdb                     4.0.7                    pypi_0    pypi
gitpython                 3.1.24                   pypi_0    pypi
graphite2                 1.3.13            h58526e2_1001    conda-forge
greenlet                  1.1.1            py39he80948d_0    conda-forge
gsl                       2.7                  he838d99_0    conda-forge
gxx_impl_linux-64         9.4.0                h03d3576_9    conda-forge
gxx_linux-64              9.4.0                h0316aca_1    conda-forge
harfbuzz                  2.9.1                h83ec7ef_1    conda-forge
icu                       68.1                 h58526e2_0    conda-forge
idna                      3.1                pyhd3deb0d_0    conda-forge
importlib-metadata        4.6.4            py39hf3d152e_0    conda-forge
ipykernel                 6.2.0            py39hef51801_0    conda-forge
ipython                   7.26.0           py39hef51801_0    conda-forge
ipython_genutils          0.2.0                      py_1    conda-forge
jbig                      2.1               h7f98852_2003    conda-forge
jedi                      0.18.0           py39hf3d152e_2    conda-forge
jinja2                    3.0.1              pyhd8ed1ab_0    conda-forge
jpeg                      9d                   h36c2ea0_0    conda-forge
json5                     0.9.5              pyh9f0ad1d_0    conda-forge
jsonschema                3.2.0              pyhd8ed1ab_3    conda-forge
jupyter-rsession-proxy    1.2                      pypi_0    pypi
jupyter-server-mathjax    0.2.3                    pypi_0    pypi
jupyter-server-proxy      1.6.0                    pypi_0    pypi
jupyter_client            6.1.12             pyhd8ed1ab_0    conda-forge
jupyter_core              4.7.1            py39hf3d152e_0    conda-forge
jupyter_server            1.10.2             pyhd8ed1ab_0    conda-forge
jupyter_telemetry         0.1.0              pyhd8ed1ab_1    conda-forge
jupyterhub                1.4.2            py39hf3d152e_0    conda-forge
jupyterhub-base           1.4.2            py39hf3d152e_0    conda-forge
jupyterlab                3.1.7              pyhd8ed1ab_0    conda-forge
jupyterlab-git            0.32.2                   pypi_0    pypi
jupyterlab_pygments       0.1.2              pyh9f0ad1d_0    conda-forge
jupyterlab_server         2.7.1              pyhd8ed1ab_0    conda-forge
kernel-headers_linux-64   2.6.32              he073ed8_14    conda-forge
krb5                      1.19.2               hcc1bbae_0    conda-forge
ld_impl_linux-64          2.36.1               hea4e1c9_2    conda-forge
lerc                      2.2.1                h9c3ff4c_0    conda-forge
libarchive                3.5.1                hccf745f_2    conda-forge
libblas                   3.9.0           11_linux64_openblas    conda-forge
libcblas                  3.9.0           11_linux64_openblas    conda-forge
libcurl                   7.78.0               h2574ce0_0    conda-forge
libdeflate                1.7                  h7f98852_5    conda-forge
libedit                   3.1.20191231         he28a2e2_2    conda-forge
libev                     4.33                 h516909a_1    conda-forge
libffi                    3.3                  h58526e2_2    conda-forge
libgcc-devel_linux-64     9.4.0                hd854feb_9    conda-forge
libgcc-ng                 11.1.0               hc902ee8_8    conda-forge
libgfortran-ng            11.2.0               h69a702a_9    conda-forge
libgfortran5              11.2.0               h5c6108e_9    conda-forge
libgit2                   1.1.1                hee63804_1    conda-forge
libglib                   2.68.4               h3e27bee_0    conda-forge
libgomp                   11.1.0               hc902ee8_8    conda-forge
libiconv                  1.16                 h516909a_0    conda-forge
liblapack                 3.9.0           11_linux64_openblas    conda-forge
libnghttp2                1.43.0               h812cca2_0    conda-forge
libopenblas               0.3.17          pthreads_h8fe5266_1    conda-forge
libpng                    1.6.37               h21135ba_2    conda-forge
libsanitizer              9.4.0                h79bfe98_9    conda-forge
libsodium                 1.0.18               h36c2ea0_1    conda-forge
libsolv                   0.7.19               h780b84a_5    conda-forge
libssh2                   1.9.0                ha56f1ee_6    conda-forge
libstdcxx-devel_linux-64  9.4.0                hd854feb_9    conda-forge
libstdcxx-ng              11.1.0               h56837e0_8    conda-forge
libtiff                   4.3.0                hf544144_1    conda-forge
libuuid                   2.32.1            h7f98852_1000    conda-forge
libuv                     1.42.0               h7f98852_0    conda-forge
libwebp-base              1.2.1                h7f98852_0    conda-forge
libxcb                    1.13              h7f98852_1003    conda-forge
libxml2                   2.9.12               h72842e0_0    conda-forge
lz4-c                     1.9.3                h9c3ff4c_1    conda-forge
lzo                       2.10              h516909a_1000    conda-forge
make                      4.3                  hd18ef5c_1    conda-forge
mako                      1.1.5              pyhd8ed1ab_0    conda-forge
mamba                     0.15.3           py39h951de11_0    conda-forge
markupsafe                2.0.1            py39h3811e60_0    conda-forge
matplotlib-inline         0.1.2              pyhd8ed1ab_2    conda-forge
mistune                   0.8.4           py39h3811e60_1004    conda-forge
multidict                 5.2.0                    pypi_0    pypi
nbclassic                 0.3.1              pyhd8ed1ab_1    conda-forge
nbclient                  0.5.4              pyhd8ed1ab_0    conda-forge
nbconvert                 6.1.0            py39hf3d152e_0    conda-forge
nbdime                    3.1.0                    pypi_0    pypi
nbformat                  5.1.3              pyhd8ed1ab_0    conda-forge
nbgitpuller               0.10.1                   pypi_0    pypi
ncurses                   6.2                  h58526e2_4    conda-forge
nest-asyncio              1.5.1              pyhd8ed1ab_0    conda-forge
nodejs                    14.17.4              h92b4a50_0    conda-forge
notebook                  6.4.3              pyha770c72_0    conda-forge
oauthlib                  3.1.1              pyhd8ed1ab_0    conda-forge
openssl                   1.1.1l               h7f98852_0    conda-forge
packaging                 21.0               pyhd8ed1ab_0    conda-forge
pamela                    1.0.0                      py_0    conda-forge
pandoc                    2.14.1               h7f98852_0    conda-forge
pandocfilters             1.4.2                      py_1    conda-forge
pango                     1.48.10              hb8ff022_1    conda-forge
parso                     0.8.2              pyhd8ed1ab_0    conda-forge
pcre                      8.45                 h9c3ff4c_0    conda-forge
pcre2                     10.37                h032f7d1_0    conda-forge
pexpect                   4.8.0              pyh9f0ad1d_2    conda-forge
pickleshare               0.7.5                   py_1003    conda-forge
pip                       21.2.4             pyhd8ed1ab_0    conda-forge
pixman                    0.40.0               h36c2ea0_0    conda-forge
prometheus_client         0.11.0             pyhd8ed1ab_0    conda-forge
prompt-toolkit            3.0.19             pyha770c72_0    conda-forge
pthread-stubs             0.4               h36c2ea0_1001    conda-forge
ptyprocess                0.7.0              pyhd3deb0d_0    conda-forge
pycosat                   0.6.3           py39h3811e60_1006    conda-forge
pycparser                 2.20               pyh9f0ad1d_2    conda-forge
pycurl                    7.44.1           py39h72e3413_0    conda-forge
pygments                  2.10.0             pyhd8ed1ab_0    conda-forge
pyjwt                     2.1.0              pyhd8ed1ab_0    conda-forge
pyopenssl                 20.0.1             pyhd8ed1ab_0    conda-forge
pyparsing                 2.4.7              pyh9f0ad1d_0    conda-forge
pyrsistent                0.17.3           py39h3811e60_2    conda-forge
pysocks                   1.7.1            py39hf3d152e_3    conda-forge
python                    3.9.6           h49503c6_1_cpython    conda-forge
python-dateutil           2.8.2              pyhd8ed1ab_0    conda-forge
python-editor             1.0.4                      py_0    conda-forge
python-json-logger        2.0.1              pyh9f0ad1d_0    conda-forge
python_abi                3.9                      2_cp39    conda-forge
pytz                      2021.1             pyhd8ed1ab_0    conda-forge
pyzmq                     22.2.1           py39h37b5a0c_0    conda-forge
r-askpass                 1.1               r41hcfec24a_2    conda-forge
r-assertthat              0.2.1             r41hc72bb7e_2    conda-forge
r-backports               1.2.1             r41hcfec24a_0    conda-forge
r-base                    4.1.1                hb93adac_1    conda-forge
r-base64enc               0.1_3           r41hcfec24a_1004    conda-forge
r-bit                     4.0.4             r41hcfec24a_0    conda-forge
r-bit64                   4.0.5             r41hcfec24a_0    conda-forge
r-bitops                  1.0_7             r41hcfec24a_0    conda-forge
r-blob                    1.2.2             r41hc72bb7e_0    conda-forge
r-brew                    1.0_6           r41hc72bb7e_1003    conda-forge
r-brio                    1.1.2             r41hcfec24a_0    conda-forge
r-broom                   0.7.9             r41hc72bb7e_0    conda-forge
r-bslib                   0.3.0             r41hc72bb7e_0    conda-forge
r-cachem                  1.0.6             r41hcfec24a_0    conda-forge
r-callr                   3.7.0             r41hc72bb7e_0    conda-forge
r-caret                   6.0_89            r41hcfec24a_0    conda-forge
r-cellranger              1.1.0           r41hc72bb7e_1003    conda-forge
r-class                   7.3_19            r41hcfec24a_0    conda-forge
r-cli                     3.0.1             r41h03ef668_1    conda-forge
r-clipr                   0.7.1             r41hc72bb7e_0    conda-forge
r-codetools               0.2_18            r41hc72bb7e_0    conda-forge
r-colorspace              2.0_2             r41hcfec24a_0    conda-forge
r-commonmark              1.7             r41hcfec24a_1002    conda-forge
r-conflicted              1.0.4             r41hc72bb7e_2    conda-forge
r-covr                    3.5.1             r41h03ef668_0    conda-forge
r-cpp11                   0.4.0             r41hc72bb7e_0    conda-forge
r-crayon                  1.4.1             r41hc72bb7e_0    conda-forge
r-credentials             1.3.1             r41hc72bb7e_0    conda-forge
r-crosstalk               1.1.1             r41hc72bb7e_0    conda-forge
r-curl                    4.3.2             r41hcfec24a_0    conda-forge
r-data.table              1.14.2            r41hcfec24a_0    conda-forge
r-dbi                     1.1.1             r41hc72bb7e_0    conda-forge
r-dbplyr                  2.1.1             r41hc72bb7e_0    conda-forge
r-desc                    1.4.0             r41hc72bb7e_0    conda-forge
r-devtools                2.4.2             r41hc72bb7e_0    conda-forge
r-dials                   0.0.10            r41hc72bb7e_0    conda-forge
r-dicedesign              1.9               r41hcfec24a_0    conda-forge
r-diffobj                 0.3.4             r41hcfec24a_0    conda-forge
r-digest                  0.6.28            r41h03ef668_0    conda-forge
r-dplyr                   1.0.7             r41h03ef668_0    conda-forge
r-dt                      0.19              r41hc72bb7e_0    conda-forge
r-dtplyr                  1.1.0             r41hc72bb7e_0    conda-forge
r-e1071                   1.7_9             r41h03ef668_0    conda-forge
r-ellipsis                0.3.2             r41hcfec24a_0    conda-forge
r-evaluate                0.14              r41hc72bb7e_2    conda-forge
r-fansi                   0.4.2             r41hcfec24a_0    conda-forge
r-farver                  2.1.0             r41h03ef668_0    conda-forge
r-fastmap                 1.1.0             r41h03ef668_0    conda-forge
r-fontawesome             0.2.2             r41hc72bb7e_0    conda-forge
r-forcats                 0.5.1             r41hc72bb7e_0    conda-forge
r-foreach                 1.5.1             r41hc72bb7e_0    conda-forge
r-forecast                8.15              r41h6dc32e9_0    conda-forge
r-fracdiff                1.5_1             r41hbfbffee_1    conda-forge
r-fs                      1.5.0             r41h03ef668_0    conda-forge
r-furrr                   0.2.3             r41hc72bb7e_0    conda-forge
r-future                  1.22.1            r41hc72bb7e_0    conda-forge
r-future.apply            1.8.1             r41hc72bb7e_0    conda-forge
r-gargle                  1.2.0             r41hc72bb7e_0    conda-forge
r-generics                0.1.0             r41hc72bb7e_0    conda-forge
r-gert                    1.3.2             r41hbd84cd2_0    conda-forge
r-ggplot2                 3.3.5             r41hc72bb7e_0    conda-forge
r-gh                      1.3.0             r41hc72bb7e_0    conda-forge
r-git2r                   0.28.0            r41hf628c3e_0    conda-forge
r-gitcreds                0.1.1             r41hc72bb7e_0    conda-forge
r-globals                 0.14.0            r41hc72bb7e_0    conda-forge
r-glue                    1.4.2             r41hcfec24a_0    conda-forge
r-googledrive             2.0.0             r41hc72bb7e_0    conda-forge
r-googlesheets4           1.0.0             r41h785f33e_0    conda-forge
r-gower                   0.2.2             r41hcfec24a_0    conda-forge
r-gpfit                   1.0_8             r41hc72bb7e_1    conda-forge
r-gtable                  0.3.0             r41hc72bb7e_3    conda-forge
r-hardhat                 0.1.6             r41hc72bb7e_0    conda-forge
r-haven                   2.4.3             r41h2713e49_0    conda-forge
r-hexbin                  1.28.2            r41h859d828_0    conda-forge
r-highr                   0.9               r41hc72bb7e_0    conda-forge
r-hms                     1.1.1             r41hc72bb7e_0    conda-forge
r-htmltools               0.5.2             r41h03ef668_0    conda-forge
r-htmlwidgets             1.5.4             r41hc72bb7e_0    conda-forge
r-httpuv                  1.6.3             r41h03ef668_0    conda-forge
r-httr                    1.4.2             r41hc72bb7e_0    conda-forge
r-ids                     1.0.1             r41hc72bb7e_1    conda-forge
r-infer                   1.0.0             r41hc72bb7e_0    conda-forge
r-ini                     0.3.1           r41hc72bb7e_1003    conda-forge
r-ipred                   0.9_12            r41hcfec24a_0    conda-forge
r-irdisplay               1.0               r41hd8ed1ab_0    conda-forge
r-irkernel                1.2               r41hc72bb7e_0    conda-forge
r-isoband                 0.2.5             r41h03ef668_0    conda-forge
r-iterators               1.0.13            r41hc72bb7e_0    conda-forge
r-jquerylib               0.1.4             r41hc72bb7e_0    conda-forge
r-jsonlite                1.7.2             r41hcfec24a_0    conda-forge
r-kernsmooth              2.23_20           r41h742201e_0    conda-forge
r-knitr                   1.35              r41hc72bb7e_0    conda-forge
r-labeling                0.4.2             r41hc72bb7e_0    conda-forge
r-later                   1.2.0             r41h03ef668_0    conda-forge
r-lattice                 0.20_45           r41hcfec24a_0    conda-forge
r-lava                    1.6.10            r41hc72bb7e_0    conda-forge
r-lazyeval                0.2.2             r41hcfec24a_2    conda-forge
r-lhs                     1.1.3             r41h03ef668_1    conda-forge
r-lifecycle               1.0.1             r41hc72bb7e_0    conda-forge
r-listenv                 0.8.0             r41hc72bb7e_1    conda-forge
r-lmtest                  0.9_38            r41h859d828_1    conda-forge
r-lubridate               1.7.10            r41h03ef668_0    conda-forge
r-magrittr                2.0.1             r41hcfec24a_1    conda-forge
r-markdown                1.1               r41hcfec24a_1    conda-forge
r-mass                    7.3_54            r41hcfec24a_0    conda-forge
r-matrix                  1.3_4             r41he454529_0    conda-forge
r-memoise                 2.0.0             r41hc72bb7e_0    conda-forge
r-mgcv                    1.8_37            r41he454529_0    conda-forge
r-mime                    0.12              r41hcfec24a_0    conda-forge
r-modeldata               0.1.1             r41hc72bb7e_0    conda-forge
r-modelmetrics            1.2.2.2           r41h03ef668_1    conda-forge
r-modelr                  0.1.8             r41hc72bb7e_0    conda-forge
r-munsell                 0.5.0           r41hc72bb7e_1003    conda-forge
r-nlme                    3.1_153           r41h859d828_0    conda-forge
r-nnet                    7.3_16            r41hcfec24a_0    conda-forge
r-numderiv                2016.8_1.1        r41hc72bb7e_3    conda-forge
r-nycflights13            1.0.2             r41hc72bb7e_0    conda-forge
r-openssl                 1.4.5             r41he36bf35_0    conda-forge
r-parallelly              1.28.1            r41hc72bb7e_0    conda-forge
r-parsnip                 0.1.7             r41hc72bb7e_0    conda-forge
r-patchwork               1.1.1             r41hc72bb7e_0    conda-forge
r-pbdzmq                  0.3_5             r41h42bf92c_1    conda-forge
r-pillar                  1.6.3             r41hc72bb7e_0    conda-forge
r-pkgbuild                1.2.0             r41hc72bb7e_0    conda-forge
r-pkgconfig               2.0.3             r41hc72bb7e_1    conda-forge
r-pkgload                 1.2.2             r41h03ef668_0    conda-forge
r-plogr                   0.2.0           r41hc72bb7e_1003    conda-forge
r-plyr                    1.8.6             r41h03ef668_1    conda-forge
r-praise                  1.0.0           r41hc72bb7e_1004    conda-forge
r-prettyunits             1.1.1             r41hc72bb7e_1    conda-forge
r-proc                    1.18.0            r41h03ef668_0    conda-forge
r-processx                3.5.2             r41hcfec24a_0    conda-forge
r-prodlim                 2019.11.13        r41h03ef668_1    conda-forge
r-progress                1.2.2             r41hc72bb7e_2    conda-forge
r-progressr               0.9.0             r41hc72bb7e_0    conda-forge
r-promises                1.2.0.1           r41h03ef668_0    conda-forge
r-proxy                   0.4_26            r41hcfec24a_0    conda-forge
r-ps                      1.6.0             r41hcfec24a_0    conda-forge
r-purrr                   0.3.4             r41hcfec24a_1    conda-forge
r-quadprog                1.5_8             r41h742201e_3    conda-forge
r-quantmod                0.4.18            r41hc72bb7e_0    conda-forge
r-r6                      2.5.1             r41hc72bb7e_0    conda-forge
r-randomforest            4.6_14          r41h859d828_1004    conda-forge
r-rappdirs                0.3.3             r41hcfec24a_0    conda-forge
r-rcmdcheck               1.4.0             r41h785f33e_0    conda-forge
r-rcolorbrewer            1.1_2           r41h785f33e_1003    conda-forge
r-rcpp                    1.0.7             r41h03ef668_0    conda-forge
r-rcpparmadillo           0.10.7.0.0        r41h306847c_0    conda-forge
r-rcurl                   1.98_1.4          r41hcfec24a_0    conda-forge
r-readr                   2.0.2             r41h03ef668_0    conda-forge
r-readxl                  1.3.1             r41h2713e49_4    conda-forge
r-recipes                 0.1.17            r41hc72bb7e_0    conda-forge
r-rematch                 1.0.1           r41hc72bb7e_1003    conda-forge
r-rematch2                2.1.2             r41hc72bb7e_1    conda-forge
r-remotes                 2.4.1             r41hc72bb7e_0    conda-forge
r-repr                    1.1.3             r41h785f33e_0    conda-forge
r-reprex                  2.0.1             r41hc72bb7e_0    conda-forge
r-reshape2                1.4.4             r41h03ef668_1    conda-forge
r-rex                     1.2.0             r41hc72bb7e_1    conda-forge
r-rlang                   0.4.11            r41hcfec24a_0    conda-forge
r-rmarkdown               2.11              r41hc72bb7e_0    conda-forge
r-rodbc                   1.3_19            r41hcfec24a_0    conda-forge
r-roxygen2                7.1.2             r41h03ef668_0    conda-forge
r-rpart                   4.1_15            r41hcfec24a_2    conda-forge
r-rprojroot               2.0.2             r41hc72bb7e_0    conda-forge
r-rsample                 0.1.0             r41hc72bb7e_0    conda-forge
r-rsqlite                 2.2.8             r41h03ef668_0    conda-forge
r-rstudioapi              0.13              r41hc72bb7e_0    conda-forge
r-rversions               2.1.1             r41hc72bb7e_0    conda-forge
r-rvest                   1.0.1             r41hc72bb7e_0    conda-forge
r-sass                    0.4.0             r41h03ef668_0    conda-forge
r-scales                  1.1.1             r41hc72bb7e_0    conda-forge
r-selectr                 0.4_2             r41hc72bb7e_1    conda-forge
r-sessioninfo             1.1.1           r41hc72bb7e_1002    conda-forge
r-shiny                   1.7.1             r41h785f33e_0    conda-forge
r-slider                  0.2.2             r41hcfec24a_0    conda-forge
r-sourcetools             0.1.7           r41h9c3ff4c_1002    conda-forge
r-squarem                 2021.1            r41hc72bb7e_0    conda-forge
r-stringi                 1.7.4             r41hcabe038_0    conda-forge
r-stringr                 1.4.0             r41hc72bb7e_2    conda-forge
r-survival                3.2_13            r41hcfec24a_0    conda-forge
r-sys                     3.4               r41hcfec24a_0    conda-forge
r-testthat                3.0.4             r41h03ef668_0    conda-forge
r-tibble                  3.1.5             r41hcfec24a_0    conda-forge
r-tidymodels              0.1.4             r41hc72bb7e_0    conda-forge
r-tidyr                   1.1.4             r41h03ef668_0    conda-forge
r-tidyselect              1.1.1             r41hc72bb7e_0    conda-forge
r-tidyverse               1.3.1             r41hc72bb7e_0    conda-forge
r-timedate                3043.102        r41hc72bb7e_1002    conda-forge
r-tinytex                 0.34              r41hc72bb7e_0    conda-forge
r-tseries                 0.10_48           r41h742201e_0    conda-forge
r-ttr                     0.24.2            r41hcfec24a_0    conda-forge
r-tune                    0.1.6             r41hc72bb7e_0    conda-forge
r-tzdb                    0.1.2             r41h03ef668_2    conda-forge
r-urca                    1.3_0           r41h859d828_1006    conda-forge
r-usethis                 2.0.1             r41hc72bb7e_0    conda-forge
r-utf8                    1.2.2             r41hcfec24a_0    conda-forge
r-uuid                    0.1_4             r41hcfec24a_1    conda-forge
r-vctrs                   0.3.8             r41hcfec24a_1    conda-forge
r-viridislite             0.4.0             r41hc72bb7e_0    conda-forge
r-vroom                   1.5.5             r41h03ef668_1    conda-forge
r-waldo                   0.3.1             r41hc72bb7e_0    conda-forge
r-warp                    0.2.0             r41hcfec24a_1    conda-forge
r-whisker                 0.4               r41hc72bb7e_1    conda-forge
r-withr                   2.4.2             r41hc72bb7e_0    conda-forge
r-workflows               0.2.3             r41hc72bb7e_0    conda-forge
r-workflowsets            0.1.0             r41hc72bb7e_0    conda-forge
r-xfun                    0.26              r41h03ef668_0    conda-forge
r-xml2                    1.3.2             r41h03ef668_1    conda-forge
r-xopen                   1.0.0           r41hc72bb7e_1003    conda-forge
r-xtable                  1.8_4             r41hc72bb7e_3    conda-forge
r-xts                     0.12.1            r41hcfec24a_0    conda-forge
r-yaml                    2.2.1             r41hcfec24a_1    conda-forge
r-yardstick               0.0.8             r41h03ef668_0    conda-forge
r-zip                     2.2.0             r41hcfec24a_0    conda-forge
r-zoo                     1.8_9             r41hcfec24a_1    conda-forge
readline                  8.1                  h46c0cb4_0    conda-forge
reproc                    14.2.1               h36c2ea0_0    conda-forge
reproc-cpp                14.2.1               h58526e2_0    conda-forge
requests                  2.26.0             pyhd8ed1ab_0    conda-forge
requests-unixsocket       0.2.0                      py_0    conda-forge
ruamel.yaml               0.17.13          py39h3811e60_0    conda-forge
ruamel.yaml.clib          0.2.2            py39h3811e60_2    conda-forge
ruamel_yaml               0.15.80         py39h3811e60_1004    conda-forge
sed                       4.8                  he412f7d_0    conda-forge
send2trash                1.8.0              pyhd8ed1ab_0    conda-forge
setuptools                57.4.0           py39hf3d152e_0    conda-forge
simpervisor               0.4                      pypi_0    pypi
six                       1.16.0             pyh6c4a22f_0    conda-forge
smmap                     4.0.0                    pypi_0    pypi
sniffio                   1.2.0            py39hf3d152e_1    conda-forge
sqlalchemy                1.4.23           py39h3811e60_0    conda-forge
sqlite                    3.36.0               h9cd32fc_0    conda-forge
sysroot_linux-64          2.12                he073ed8_14    conda-forge
terminado                 0.11.1           py39hf3d152e_0    conda-forge
testpath                  0.5.0              pyhd8ed1ab_0    conda-forge
tk                        8.6.11               h21135ba_0    conda-forge
tktable                   2.10                 hb7b940f_3    conda-forge
tornado                   6.1              py39h3811e60_1    conda-forge
tqdm                      4.62.1             pyhd8ed1ab_0    conda-forge
traitlets                 5.0.5                      py_0    conda-forge
typing-extensions         3.10.0.2                 pypi_0    pypi
tzdata                    2021a                he74cb21_1    conda-forge
unixodbc                  2.3.9                hb166930_0    conda-forge
urllib3                   1.26.6             pyhd8ed1ab_0    conda-forge
wcwidth                   0.2.5              pyh9f0ad1d_2    conda-forge
webencodings              0.5.1                      py_1    conda-forge
websocket-client          0.57.0           py39hf3d152e_4    conda-forge
wheel                     0.37.0             pyhd8ed1ab_1    conda-forge
xorg-kbproto              1.0.7             h7f98852_1002    conda-forge
xorg-libice               1.0.10               h7f98852_0    conda-forge
xorg-libsm                1.2.3             hd9c2040_1000    conda-forge
xorg-libx11               1.7.2                h7f98852_0    conda-forge
xorg-libxau               1.0.9                h7f98852_0    conda-forge
xorg-libxdmcp             1.1.3                h7f98852_0    conda-forge
xorg-libxext              1.3.4                h7f98852_1    conda-forge
xorg-libxrender           0.9.10            h7f98852_1003    conda-forge
xorg-libxt                1.2.1                h7f98852_2    conda-forge
xorg-renderproto          0.11.1            h7f98852_1002    conda-forge
xorg-xextproto            7.3.0             h7f98852_1002    conda-forge
xorg-xproto               7.0.31            h7f98852_1007    conda-forge
xz                        5.2.5                h516909a_1    conda-forge
yaml                      0.2.5                h516909a_0    conda-forge
yarl                      1.6.3                    pypi_0    pypi
zeromq                    4.3.4                h9c3ff4c_0    conda-forge
zipp                      3.5.0              pyhd8ed1ab_0    conda-forge
zlib                      1.2.11            h516909a_1010    conda-forge
zstd                      1.5.0                ha95c52a_0    conda-forge
```

## R Packages

```
R version 4.1.1 (2021-08-10) -- "Kick Things"
Copyright (C) 2021 The R Foundation for Statistical Computing
Platform: x86_64-conda-linux-gnu (64-bit)

R is free software and comes with ABSOLUTELY NO WARRANTY.
You are welcome to redistribute it under the terms of the
GNU General Public License versions 2 or 3.
For more information about these matters see
https://www.gnu.org/licenses/.
```

```
> installed.packages(.Library)[, c(1,3)]
              Package         Version     
askpass       "askpass"       "1.1"       
assertthat    "assertthat"    "0.2.1"     
backports     "backports"     "1.2.1"     
base          "base"          "4.1.1"     
base64enc     "base64enc"     "0.1-3"     
bit           "bit"           "4.0.4"     
bit64         "bit64"         "4.0.5"     
bitops        "bitops"        "1.0-7"     
blob          "blob"          "1.2.2"     
brew          "brew"          "1.0-6"     
brio          "brio"          "1.1.2"     
broom         "broom"         "0.7.9"     
bslib         "bslib"         "0.3.0"     
cachem        "cachem"        "1.0.6"     
callr         "callr"         "3.7.0"     
caret         "caret"         "6.0-89"    
cellranger    "cellranger"    "1.1.0"     
class         "class"         "7.3-19"    
cli           "cli"           "3.0.1"     
clipr         "clipr"         "0.7.1"     
codetools     "codetools"     "0.2-18"    
colorspace    "colorspace"    "2.0-2"     
commonmark    "commonmark"    "1.7"       
compiler      "compiler"      "4.1.1"     
conflicted    "conflicted"    "1.0.4"     
covr          "covr"          "3.5.1"     
cpp11         "cpp11"         "0.4.0"     
crayon        "crayon"        "1.4.1"     
credentials   "credentials"   "1.3.1"     
crosstalk     "crosstalk"     "1.1.1"     
curl          "curl"          "4.3.2"     
data.table    "data.table"    "1.14.2"    
datasets      "datasets"      "4.1.1"     
DBI           "DBI"           "1.1.1"     
dbplyr        "dbplyr"        "2.1.1"     
desc          "desc"          "1.4.0"     
devtools      "devtools"      "2.4.2"     
dials         "dials"         "0.0.10"    
DiceDesign    "DiceDesign"    "1.9"       
diffobj       "diffobj"       "0.3.4"     
digest        "digest"        "0.6.28"    
dplyr         "dplyr"         "1.0.7"     
DT            "DT"            "0.19"      
dtplyr        "dtplyr"        "1.1.0"     
e1071         "e1071"         "1.7-9"     
ellipsis      "ellipsis"      "0.3.2"     
evaluate      "evaluate"      "0.14"      
fansi         "fansi"         "0.4.2"     
farver        "farver"        "2.1.0"     
fastmap       "fastmap"       "1.1.0"     
fontawesome   "fontawesome"   "0.2.2"     
forcats       "forcats"       "0.5.1"     
foreach       "foreach"       "1.5.1"     
forecast      "forecast"      "8.15"      
fracdiff      "fracdiff"      "1.5-1"     
fs            "fs"            "1.5.0"     
furrr         "furrr"         "0.2.3"     
future        "future"        "1.22.1"    
future.apply  "future.apply"  "1.8.1"     
gargle        "gargle"        "1.2.0"     
generics      "generics"      "0.1.0"     
gert          "gert"          "1.3.2"     
ggplot2       "ggplot2"       "3.3.5"     
gh            "gh"            "1.3.0"     
git2r         "git2r"         "0.28.0"    
gitcreds      "gitcreds"      "0.1.1"     
globals       "globals"       "0.14.0"    
glue          "glue"          "1.4.2"     
googledrive   "googledrive"   "2.0.0"     
googlesheets4 "googlesheets4" "1.0.0"     
gower         "gower"         "0.2.2"     
GPfit         "GPfit"         "1.0-8"     
graphics      "graphics"      "4.1.1"     
grDevices     "grDevices"     "4.1.1"     
grid          "grid"          "4.1.1"     
gtable        "gtable"        "0.3.0"     
hardhat       "hardhat"       "0.1.6"     
haven         "haven"         "2.4.3"     
hexbin        "hexbin"        "1.28.2"    
highr         "highr"         "0.9"       
hms           "hms"           "1.1.1"     
htmltools     "htmltools"     "0.5.2"     
htmlwidgets   "htmlwidgets"   "1.5.4"     
httpuv        "httpuv"        "1.6.3"     
httr          "httr"          "1.4.2"     
ids           "ids"           "1.0.1"     
infer         "infer"         "1.0.0"     
ini           "ini"           "0.3.1"     
ipred         "ipred"         "0.9-12"    
IRdisplay     "IRdisplay"     "1.0"       
IRkernel      "IRkernel"      "1.2"       
isoband       "isoband"       "0.2.5"     
iterators     "iterators"     "1.0.13"    
jquerylib     "jquerylib"     "0.1.4"     
jsonlite      "jsonlite"      "1.7.2"     
KernSmooth    "KernSmooth"    "2.23-20"   
knitr         "knitr"         "1.35"      
labeling      "labeling"      "0.4.2"     
later         "later"         "1.2.0"     
lattice       "lattice"       "0.20-45"   
lava          "lava"          "1.6.10"    
lazyeval      "lazyeval"      "0.2.2"     
lhs           "lhs"           "1.1.3"     
lifecycle     "lifecycle"     "1.0.1"     
listenv       "listenv"       "0.8.0"     
lmtest        "lmtest"        "0.9-38"    
lubridate     "lubridate"     "1.7.10"    
magrittr      "magrittr"      "2.0.1"     
markdown      "markdown"      "1.1"       
MASS          "MASS"          "7.3-54"    
Matrix        "Matrix"        "1.3-4"     
memoise       "memoise"       "2.0.0"     
methods       "methods"       "4.1.1"     
mgcv          "mgcv"          "1.8-37"    
mime          "mime"          "0.12"      
modeldata     "modeldata"     "0.1.1"     
ModelMetrics  "ModelMetrics"  "1.2.2.2"   
modelr        "modelr"        "0.1.8"     
munsell       "munsell"       "0.5.0"     
nlme          "nlme"          "3.1-153"   
nnet          "nnet"          "7.3-16"    
numDeriv      "numDeriv"      "2016.8-1.1"
nycflights13  "nycflights13"  "1.0.2"     
openssl       "openssl"       "1.4.5"     
parallel      "parallel"      "4.1.1"     
parallelly    "parallelly"    "1.28.1"    
parsnip       "parsnip"       "0.1.7"     
patchwork     "patchwork"     "1.1.1"     
pbdZMQ        "pbdZMQ"        "0.3-5"     
pillar        "pillar"        "1.6.3"     
pkgbuild      "pkgbuild"      "1.2.0"     
pkgconfig     "pkgconfig"     "2.0.3"     
pkgload       "pkgload"       "1.2.2"     
plogr         "plogr"         "0.2.0"     
plyr          "plyr"          "1.8.6"     
praise        "praise"        "1.0.0"     
prettyunits   "prettyunits"   "1.1.1"     
pROC          "pROC"          "1.18.0"    
processx      "processx"      "3.5.2"     
prodlim       "prodlim"       "2019.11.13"
progress      "progress"      "1.2.2"     
progressr     "progressr"     "0.9.0"     
promises      "promises"      "1.2.0.1"   
proxy         "proxy"         "0.4-26"    
ps            "ps"            "1.6.0"     
purrr         "purrr"         "0.3.4"     
quadprog      "quadprog"      "1.5-8"     
quantmod      "quantmod"      "0.4.18"    
R6            "R6"            "2.5.1"     
randomForest  "randomForest"  "4.6-14"    
rappdirs      "rappdirs"      "0.3.3"     
rcmdcheck     "rcmdcheck"     "1.4.0"     
RColorBrewer  "RColorBrewer"  "1.1-2"     
Rcpp          "Rcpp"          "1.0.7"     
RcppArmadillo "RcppArmadillo" "0.10.7.0.0"
RCurl         "RCurl"         "1.98-1.4"  
readr         "readr"         "2.0.2"     
readxl        "readxl"        "1.3.1"     
recipes       "recipes"       "0.1.17"    
rematch       "rematch"       "1.0.1"     
rematch2      "rematch2"      "2.1.2"     
remotes       "remotes"       "2.4.1"     
repr          "repr"          "1.1.3"     
reprex        "reprex"        "2.0.1"     
reshape2      "reshape2"      "1.4.4"     
rex           "rex"           "1.2.0"     
rlang         "rlang"         "0.4.11"    
rmarkdown     "rmarkdown"     "2.11"      
RODBC         "RODBC"         "1.3-19"    
roxygen2      "roxygen2"      "7.1.2"     
rpart         "rpart"         "4.1-15"    
rprojroot     "rprojroot"     "2.0.2"     
rsample       "rsample"       "0.1.0"     
RSQLite       "RSQLite"       "2.2.8"     
rstudioapi    "rstudioapi"    "0.13"      
rversions     "rversions"     "2.1.1"     
rvest         "rvest"         "1.0.1"     
sass          "sass"          "0.4.0"     
scales        "scales"        "1.1.1"     
selectr       "selectr"       "0.4-2"     
sessioninfo   "sessioninfo"   "1.1.1"     
shiny         "shiny"         "1.7.1"     
slider        "slider"        "0.2.2"     
sourcetools   "sourcetools"   "0.1.7"     
splines       "splines"       "4.1.1"     
SQUAREM       "SQUAREM"       "2021.1"    
stats         "stats"         "4.1.1"     
stats4        "stats4"        "4.1.1"     
stringi       "stringi"       "1.7.4"     
stringr       "stringr"       "1.4.0"     
survival      "survival"      "3.2-13"    
sys           "sys"           "3.4"       
tcltk         "tcltk"         "4.1.1"     
testthat      "testthat"      "3.0.4"     
tibble        "tibble"        "3.1.5"     
tidymodels    "tidymodels"    "0.1.4"     
tidyr         "tidyr"         "1.1.4"     
tidyselect    "tidyselect"    "1.1.1"     
tidyverse     "tidyverse"     "1.3.1"     
timeDate      "timeDate"      "3043.102"  
tinytex       "tinytex"       "0.34"      
tools         "tools"         "4.1.1"     
tseries       "tseries"       "0.10-48"   
TTR           "TTR"           "0.24.2"    
tune          "tune"          "0.1.6"     
tzdb          "tzdb"          "0.1.2"     
urca          "urca"          "1.3-0"     
usethis       "usethis"       "2.0.1"     
utf8          "utf8"          "1.2.2"     
utils         "utils"         "4.1.1"     
uuid          "uuid"          "0.1-4"     
vctrs         "vctrs"         "0.3.8"     
viridisLite   "viridisLite"   "0.4.0"     
vroom         "vroom"         "1.5.5"     
waldo         "waldo"         "0.3.1"     
warp          "warp"          "0.2.0"     
whisker       "whisker"       "0.4"       
withr         "withr"         "2.4.2"     
workflows     "workflows"     "0.2.3"     
workflowsets  "workflowsets"  "0.1.0"     
xfun          "xfun"          "0.26"      
xml2          "xml2"          "1.3.2"     
xopen         "xopen"         "1.0.0"     
xtable        "xtable"        "1.8-4"     
xts           "xts"           "0.12.1"    
yaml          "yaml"          "2.2.1"     
yardstick     "yardstick"     "0.0.8"     
zip           "zip"           "2.2.0"     
zoo           "zoo"           "1.8-9"     
> 
>
```
