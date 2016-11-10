# Recursos
## OpeNER
<p>Es una herramienta para el análisis del Lenguaje.</p>
### Configuración

Requisitos
* A mac / linux / unix kind of operating system
* JRuby 1.7.9+
* Python 2.6+
* Java 1.7+
* Perl 5+ (Viene instalado en linux)

1.  Instalar JDK 7
    - sudo add-apt-repository ppa:webupd8team/java
    - sudo apt-get update
    - sudo apt-get install oracle-java7-installer

2. Instalar rvm
    - sudo apt-get install build-essential libssl-dev libreadline5 libreadline5-dev zlib1g zlib1g-dev curl
    - \curl -sSL https://get.rvm.io | bash -s -- --ignore-dotfiles
    - echo "source $HOME/.rvm/scripts/rvm" >> ~/.bash_profile

3. Instalar jruby
    - rvm install jruby
    - export PATH=~/jruby/bin:$PATH
    - rvm use jruby
    - ruby -v
    
    ![jruby]
(https://lh3.googleusercontent.com/Kkm3hYXRXF1qkAr2Q9s0sFxtOw_xdYgly6GbiHFIOD26DwGeaaswJrtNHN6oHt0IPCCXu0wjJYp82F-PixILaGqxZYhry32z9LLOTXZnQs4T_F94t_OKW0_DefEre2mQhhBF_C0WNDWWtFbERXYPVTgDDzqnsJr3i17K2COdoqtcp_3Pzbg-VvLhMM7dcNEy0NWqzAWnvjoWPvsDSqk3eZiF4KRvWQBcjFHf4_MUbC87iTdSaagfLyzocBY7ItsRMaO-1QOnyeMJPBkVKU96kYELo7FCE8eg6KkEG-FWw0uw1I5HUab4r7nM7bfOuGr8sSLFBtsc1hg82yhTd7DQzQg34ULkro8twFkZdyUbCi61uVOYEWsC2SzvlQqrG4J0XaFwkmFgxWMBFpzjTye6zRsVjUdT6ZMX2WrHPs9LEs7ltrC6hxPR0rBVq3rD0IuEow0Fd-SSfHWX3RSt5DGLXDFOd3G3cucRPvd-CNL7ZurC4zzuBncjwMg8rg_hBsvb_dQehwEXDDJW7HCC8ctS4K5EPZtw7yY9r3coaXXqafzTqKaEkyqnTA7ViecBKSMSrtSh4W6peVE2r5Ta7pQxnKxJGzpSgZKSV1VvCDupG5y3Ldkj=w661-h45-no)

4. Instalar libarchive
    - tar xzf libarchive-2.7.0.tar.gz
    - cd libarchive-2.7.0
    - ./configure
    - make
    - make check
    - make install

5. Instalar python-lxml
    - sudo apt-get install build-essential python-dev python-setuptools
    - sudo apt-get install libxml2-dev libxslt-dev
    - sudo apt-get install python-lxml

6. Instalar Servicios de Opener
    - gem update –system → En el caso de tener un error Instalar ruby gem
    - gem install bundler
    - gem install opener-language-identifier
    - gem install opener-tokenizer
    - gem install opener-pos-taggergem install opener-tree-tagger
    - gem install opener-polarity-tagger
    - gem install opener-property-tagger
    - gem install opener-constituent-parser
    - gem install opener-ner
    - gem install opener-coreference
    - gem install opener-ned
    - gem install opener-opinion-detector
    - gem install opener-opinion-detector-basic
    - gem install opener-kaf2json
    - gem install opener-outlet
    - gem install opener-scorer

7.  Ejecutar:
    - language-identifier-server
    - tokenizer-server -p 9293
    - pos-tagger-server -p 9294
    - kaf2json-server -p 9297

## BabelNet
Es un diccionario enciclopédico Multilingüe.
### Configuración NetBeans
Requisitos
* A mac / linux / unix kind of operating system
* Java 1.7+  ---> Preferencia JDK 1.8+
* NetBeans o Eclipse ---> Preferencia NetBeans 8+

1.  Descargar los Índices y el Api desde la página de BabelNet
    
    1.1. Pagina de BabelNet
        * http://babelnet.org/download

    1.2. Crear directorio:
        * mkdir ~/data/babelnet
        * cd ~/data/babelnet

    1.3.  Extraemos dentro del directorio babelnet los índices.  
        Se creará una carpeta dentro de babelnet con el nombre de BabelNet-3.6
        * tar xjvf /home/utpl/Escritorio/Marlon_Viñán_babelnet-3.6-index-bundle.tar

    1.4. Extraemos BabelnetApi
        * cd ~/Descargas/
        * unzip BabelNet-API-3.6.1.zip

2.  Descarga de Wordnet
    * Pagina de WordNet: https://wordnet.princeton.edu/wordnet/download/current-version/
    * Extraer WordNet-3.0.tar.gz y cambiamos el nombre por wordnet

3. Configuración NetBeans
    
    3.1. Crear un proyecto Netbeans

    3.2. Copiar las carpetas config/ y resources/ que se encuentran en el BabelNet-API en nuestro proyecto NetBeans.

    3.3. Agregar todos los .jar que se encuentran en lib/ del BabelNet-API. También agregar el api-3.6.jar que    se encuentra en el BabelNet-API.

        Proyecto-->Propiedades-->Librerías-->Add JAR/Folder-->seleccionar todos los .jar de lib/ y api-3.6.jar

    3.4. Agregar la carpeta config que agregamos al proyecto como carpeta de Configuraciones.

        Proyecto-->Propiedades-->Librerías-->Add JAR/Folder-->seleccionar la carpeta config agregada al proyecto.

### Configuración BabelNet

Dentro de config/

1. Editar el archivo babelnet.var.properties: agregar la ruta de BabelNet y comentar babelnet.key

    \#babelnet.key=your_key

    babelnet.dir=/media/calosh/F862411D6240E1CC/BabelNet-3.6


2. Editar el archivo jlt.var.properties y agregar la ruta de wordNet

    jlt.wordnetPrefix=/home/calosh/wordnet

