# Servidor GALAXY local amb Docker (MacOS Sequoia amb processador Intel)

Abans de començar, assegureu-vos que teniu instal·lat Docker Desktop i que el
servei està en funcionament.

Per augmentar la memòria disponible per a Docker, obriu Docker Desktop, aneu a
Preferències > Recursos > Memòria i establiu un valor superior a 4 GB.

![](img/RAM.jpeg)

Per executar un servidor Galaxy local amb Docker, executeu la següent ordre en
una terminal:

```shell
docker run -d --name galaxy-local \
  -p 8080:80 -p 8021:21 -p 8022:22 \
  -v galaxy_export_vol:/export/ \
  quay.io/bgruening/galaxy
```

Les credencials per defecte de l'administració de Galaxy són:

- Usuari: `admin`
- Contrasenya: `password`
- api_key: `fakekey`

Per impedir que el Mac entri en mode de repòs, executeu la següent ordre en una
terminal:

```shell
caffeinate -i
```

## Instal·lar les eines de la PAC

Accedir a la pàgina d'instal·lació d'eines
[https://localhost:8080/tools](https://localhost:8080/tools) i instal·lar les
següents eines:

- sra_tools (iuc)
- fastqc (devteam)
- multiqc (iuc)
- rgrnastar (iuc)
- featurecounts (iuc)
- deseq2 (iuc)
- deeptools_bam_coverage (bgruening)
- bowtie2 (devteam)
- macs2 (iuc)
- bedtools (iuc)
- data_manager_fetch_genome_dbkeys_all_fasta (devteam)
- data_manager_bowtie2_index_builder (devteam)

## Descarregar el genoma mm10 i crear els índexs de Bowtie2

Des de la pàgina Local Data, descarregueu el genoma mm10 i creeu els índexs de
Bowtie2.

Ves a Admin → Local Data, executa primer el Data Manager de descàrrega de
genoma/FASTA triant mm10 (font UCSC) i, quan acabi, executa el Data Manager de
Bowtie2 index builder seleccionant el FASTA d'mm10 que acabes de descarregar.

![](img/mm10.jpeg)

Reiniciem el contenidor per tal que el genoma mm10 estigui disponible per a
totes les eines:

```shell
docker restart galaxy-local
```

Si encara no apareix el genoma mm10 a les eines, pots comprovar si el fitxer
mm10.fa i el fitxer all_fasta.loc estan disponibles dins del contenidor amb les
següents ordres:

```shell
docker exec -it galaxy-local bash -c \
  "find / -name 'mm10.fa' -o -name 'all_fasta.loc' \
  2>/dev/null"
```

```shell
docker exec -it galaxy-local bash -c \
  "cat /export/galaxy/tool-data/shed/all_fasta.loc"
```

Si no apareix el genoma mm10, pots copiar manualment el fitxer mm10.fa i afegir
la línia corresponent a all_fasta.loc amb les següents ordres:

```shell
docker exec -it galaxy-local bash -c \
  "mkdir -p /export/galaxy/tool-data/mm10/seq && \
  cp /export/galaxy/database/files/000/dataset_1_files/mm10.fa \
  /export/galaxy/tool-data/mm10/seq/mm10.fa && \
  printf 'mm10\tmm10\tMouse (mm10)\t/export/galaxy/tool-data/mm10/seq/mm10.fa\n' >> \
  /export/galaxy/tool-data/shed/all_fasta.loc"
```

```shell
docker restart galaxy-local
```

## Crear els índexs de Bowtie2

Si ja apareix el genoma mm10 a les eines, ja pots fer servir Bowtie2 per al
mapping de les teves lectures.

Deixa Source FASTA Sequence a Mouse (mm10) (pots deixar en blanc Name of
sequence i ID for sequence perquè es generin automàticament) i fes clic a Run
Tool.

![](img/Bowtie2.jpeg)

## Crear els índexs de RNA STAR

Per a què RNA STAR mostri mm10, cal crear els índexs de RNA STAR per a aquest genoma.

Baixa el fitxer GTF d'anotació de GENCODE amb la següent ordre:

```shell
curl -L -o mm10.gtf.gz https://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_mouse/release_M25/gencode.vM25.annotation.gtf.gz
gunzip -f mm10.gtf.gz
docker cp mm10.gtf galaxy-local:/export/galaxy/tool-data/mm10/seq/mm10.gtf
```

Troba la ruta de l'executable STAR dins del contenidor amb la següent ordre:

```shell
docker exec -it galaxy-local bash -c \
  "find /export/tool_deps/_conda/envs/ -name STAR -type f -executable 2>/dev/null"
```

/export/tool_deps/\_conda/envs/mulled-v1-2587c2c4c73f06c66693919d27659bb7b97e119c8d24463373752affcf535671/bin/STAR

Crea els índexs de RNA STAR amb la següent ordre (canvia la ruta de
l'executable STAR si és diferent):

```shell
docker exec -it galaxy-local bash -c \
  "mkdir -p /export/galaxy/tool-data/mm10/star && \
  export PATH=/export/tool_deps/_conda/envs/mulled-v1-2587c2c4c73f06c66693919d27659bb7b97e119c8d24463373752affcf535671/bin:\$PATH && \
  STAR --runThreadN 4 --runMode genomeGenerate \
  --genomeDir /export/galaxy/tool-data/mm10/star \
  --genomeFastaFiles /export/galaxy/tool-data/mm10/seq/mm10.fa \
  --sjdbGTFfile /export/galaxy/tool-data/mm10/seq/mm10.gtf \
  --sjdbOverhang 100"
```

Obtenir la versió de STAR amb la següent ordre (canvia la ruta de l'executable STAR si és diferent), per tal d'afegir-la a rnastar_index2x_versioned.loc:

```shell
docker exec galaxy-local bash -c \
  "export PATH=/export/tool_deps/_conda/envs/mulled-v1-2587c2c4c73f06c66693919d27659bb7b97e119c8d24463373752affcf535671/bin:\$PATH && \
  STAR --version"
```

Afegir la línia corresponent a rnastar_index2x_versioned.loc amb la següent ordre:

```shell
docker exec galaxy-local bash -c \
  "printf 'mm10_star_2.7.11b_100\tmm10\tMouse (mm10) - STAR 2.7.11b (overhang 100)\t/export/galaxy/tool-data/mm10/star\t1\t2.7.4a\n' >> \
  /export/galaxy/tool-data/shed/rnastar_index2x_versioned.loc"
```

```shell
docker exec galaxy-local bash -c \
  "printf 'mm10_star_2.7.11b_nogtf\tmm10\tMouse (mm10) - STAR 2.7.11b (no builtin GTF)\t/export/galaxy/tool-data/mm10/star\t0\t2.7.4a\n' >> \
  /export/galaxy/tool-data/shed/rnastar_index2x_versioned.loc && tail -n 2 /export/galaxy/tool-data/shed/rnastar_index2x_versioned.loc"
```

Després de crear els índexs, reinicia el contenidor per tal que RNA STAR pugui
veure els índexs:

```shell
docker restart galaxy-local
```

La versió de STAR que s'ha afegit a rnastar_index2x_versioned.loc ha de coincidir amb la versió que apareix a la pàgina d'instal·lació d'eines, a la secció de RNA STAR.

```shell
docker exec galaxy-local bash -c \
  "sed -n '10,46p' /export/galaxy/database/shed_tools/toolshed.g2.bx.psu.edu/repos/iuc/rgrnastar/090ac6a3da21/rgrnastar/macros.xml"
```

```xml
    <!-- STAR index version compatible with this version of STAR
    This is the STAR version that introduced the index structure expected
    by the current version.
    It can be found for any specific version of STAR with:
    STAR -h | grep versionGenome
    or by looking for the versionGenome parameter in source/parametersDefault
    of STAR's source code -->
    <token name="@IDX_VERSION@">2.7.4a</token>
    <token name="@IDX_VERSION_SUFFIX@">4</token>
    <token name="@IDX_DATA_TABLE@">rnastar_index2x_versioned</token>
    <xml name="requirements">
        <requirements>
            <requirement type="package" version="@TOOL_VERSION@">star</requirement>
            <requirement type="package" version="1.18">samtools</requirement>
            <requirement type="package" version="1.13">gzip</requirement>
            <yield/>
        </requirements>
    </xml>
    <xml name="edam">
        <edam_topics>
            <edam_topic>topic_3170</edam_topic>
            <edam_topic>topic_3308</edam_topic>
        </edam_topics>
        <edam_operations>
            <edam_operation>operation_0292</edam_operation>
        </edam_operations>
    </xml>
    <xml name="index_selection" token_with_gene_model="0">
        <param argument="--genomeDir" type="select" label="Select reference genome" help="If your genome of interest is not listed, contact the Galaxy team">
            <options from_data_table="@IDX_DATA_TABLE@">
                <filter type="static_value" column="4" value="@WITH_GENE_MODEL@"/>
                <filter type="static_value" column="5" value="@IDX_VERSION@"/>
                <filter type="sort_by" column="2"/>
                <validator type="no_options" message="No indexes are available for the selected input dataset"/>
            </options>
        </param>
    </xml>
```

### (OPCIONAL)

Baixar el genoma GRCm38.p6 de GENCODE i copiar-lo a la carpeta de seqüències de mm10:

```shell
curl -L -o GRCm38.p6.genome.fa.gz https://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_mouse/release_M25/GRCm38.p6.genome.fa.gz
gunzip -f GRCm38.p6.genome.fa.gz
docker cp GRCm38.p6.genome.fa galaxy-local:/export/galaxy/tool-data/mm10/seq/GRCm38.p6.genome.fa
```

```shell
docker exec -it galaxy-local bash -c \
  "mkdir -p /export/galaxy/tool-data/mm10/star && \
  export PATH=/export/tool_deps/_conda/envs/mulled-v1-2587c2c4c73f06c66693919d27659bb7b97e119c8d24463373752affcf535671/bin:\$PATH && \
  STAR --runThreadN 4 --runMode genomeGenerate \
  --genomeDir /export/galaxy/tool-data/mm10/star \
  --genomeFastaFiles /export/galaxy/tool-data/mm10/seq/GRCm38.p6.genome.fa \
  --sjdbGTFfile /export/galaxy/tool-data/mm10/seq/mm10.gtf \
  --sjdbOverhang 100"
```
