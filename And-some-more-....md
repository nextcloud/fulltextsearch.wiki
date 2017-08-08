You can display suggestions when searching:

- edit the file **\<your_solr_home\>/data_driven_schema_configs/conf/solrconfig.xml**
- add this at the beginning of the file, after the **<?xml version=[...] ?>**:

>     <?xml version="1.0" encoding="UTF-8" ?>
>     <!DOCTYPE config [
>        <!ENTITY nextant_component SYSTEM "/absolute/path/to/your/nextcloud/apps/nextant/config/nextant_solrconfig.xml">
>        ]>

- add **&nextant_component;** at the end of the file, before **\</config\>**:

>     &nextant_component;
>     </config>

- save and close the _solrconfig.xml_ file.
- edit **/etc/default/solr.in.sh**
- add this at the end of the file:

>     SOLR_OPTS="$SOLR_OPTS -Dsolr.allow.unsafe.resourceloading=true"

- restart your Solr.

## Change OCR language

`vim /opt/solr/contrib/extraction/lib/tika-parsers-1.13.jar`

open the file `TesseractOCRConfig.properties`

change

`language=eng`

to your preferred language, save, exit and restart Solr.

### Example for german

`language=deu`

### List installed languages

`dpkg -l | grep tesseract | awk -Focr- '{print $2}' | awk '{print $1}' | grep -v ^$`

### More info

https://wiki.apache.org/tika/TikaOCR