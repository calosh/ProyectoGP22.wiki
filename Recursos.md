# Algoritmo Lesk

## Recursos
### OpeNER
<p>Es una herramienta para el análisis del Lenguaje.</p>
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

### BabelNet
<p>Es un diccionario enciclopédico Multilingüe.</p>
1. Configuración