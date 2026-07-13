# Cotuba 📚

[![Java Version](https://img.shields.io/badge/Java-25-orange.svg)](https://www.oracle.com/java/)
[![Maven](https://img.shields.io/badge/Maven-Build-blue.svg)](https://maven.apache.org/)
[![CDI](https://img.shields.io/badge/CDI-Weld%206.0-green.svg)](https://weld.cdi-spec.org/)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

O **Cotuba** é uma ferramenta de linha de comando (CLI) desenvolvida em Java para compilar livros e documentos digitais. Ele lê arquivos no formato Markdown (`.md`), renderiza seu conteúdo e gera e-books estruturados nos formatos **PDF** e **EPUB**.

Este projeto foi reestruturado de um formato monolítico ("God Class") para uma arquitetura desacoplada e modular, aplicando rigorosamente os princípios **SOLID**, **Domain-Driven Design (DDD)** tático e o uso avançado de **Injeção de Dependências (CDI/Weld)**.

---

## 📌 Sumário

- [🛠️ Pré-requisitos](#%EF%B8%8F-pré-requisitos)
- [🚀 Instalação e Execução](#-instalação-e-execução)
- [⚙️ Configurações](#%EF%B8%8F-configurações)
- [💻 Uso da CLI](#-uso-da-cli)
- [🏗️ Jornada de Refatoração (Evolução do Projeto)](#%EF%B8%8F-jornada-de-refatoração-evolução-do-projeto)
- [🧩 Princípios de Design & Padrões Aplicados](#-princípios-de-design--padrões-aplicados)
- [📂 Estrutura do Projeto](#-estrutura-do-projeto)
- [🧪 Testes de Integração](#-testes-de-integração)
- [📄 Licença](#-licença)

---

## 🛠️ Pré-requisitos

Para buildar e executar o Cotuba, você precisará de:
- **Java JDK 25** ou superior
- **Apache Maven** 3.8+

---

## 🚀 Instalação e Execução

### 1. Clonar o repositório
```bash
git clone https://github.com/gabriellmelo10/modulo5-projeto-cotuba.git
cd modulo5-projeto-cotuba/cotuba
```

### 2. Compilar e Empacotar (Gerando o Uber-JAR)
O projeto utiliza o `maven-shade-plugin` para empacotar todas as dependências em um único arquivo JAR executável.
```bash
mvn clean package
```
Isso gerará o arquivo `cotuba-1.0-SNAPSHOT.jar` dentro do diretório `target/`.

### 3. Executar
Você pode rodar a aplicação executando:
```bash
java -jar target/cotuba-1.0-SNAPSHOT.jar [opções]
```

---

## ⚙️ Configurações

O Cotuba exige a presença de um arquivo chamado `ebook.properties` no diretório onde os arquivos Markdown estão localizados. Este arquivo define os metadados do e-book.

### Exemplo de `ebook.properties`:
```properties
cotuba.ebook.titulo=Arquitetura Limpa na Prática
cotuba.ebook.autor=Gabriel Melo
```

---

## 💻 Uso da CLI

A CLI disponibiliza os seguintes parâmetros para customização da geração:

```bash
Uso: cotuba [-d <dir>] [-f <format>] [-o <file>] [-v]

Opções:
 -d, --dir <arg>      Diretório que contém os arquivos .md e o arquivo ebook.properties. 
                      (Padrão: diretório atual)
 -f, --format <arg>   Formato de saída do e-book. Opções: pdf, epub. 
                      (Padrão: pdf)
 -o, --output <arg>   Caminho e nome do arquivo de saída gerado. 
                      (Padrão: book.{formato})
 -v, --verbose        Habilita a exibição detalhada de erros (stacktrace) no console.
```

### Exemplos de uso:

*   **Gerar PDF a partir do diretório atual:**
    ```bash
    java -jar target/cotuba-1.0-SNAPSHOT.jar
    ```

*   **Gerar EPUB especificando o diretório de origem e o nome do arquivo final:**
    ```bash
    java -jar target/cotuba-1.0-SNAPSHOT.jar -d /caminho/dos/markdowns -f epub -o meu-livro.epub
    ```

---

## 🏗️ Jornada de Refatoração (Evolução do Projeto)

O Cotuba serve como um excelente laboratório prático para demonstrar a transição de um sistema altamente acoplado para uma arquitetura limpa e flexível. O desenvolvimento foi estruturado nas seguintes etapas:

### 01. Cotuba: Conhecendo o projeto e configurando o ambiente
*   **Problema Inicial:** A base de código legada concentrava todas as responsabilidades (parse da linha de comando, leitura de arquivos, renderização HTML e escritas de PDF/EPUB) em uma única classe central (**God Class**), apresentando alto nível de acoplamento e complexidade de manutenção.
*   **Ações:** Configuração e padronização do ambiente de compilação com Maven (JDK 25) e mapeamento dos principais pontos de melhoria e code smells arquiteturais.

### 02. Single Responsibility: Melhorando a Coesão do Cotuba
*   **Objetivo:** Aplicar o princípio **SRP (Single Responsibility Principle)** do SOLID para desmembrar a God Class em componentes altamente coesos.
*   **Ações:** Divisão da classe monolítica original, isolando as responsabilidades de leitura dos parâmetros da CLI, carregamento de metadados das propriedades e motores de geração. Introdução clara do conceito de *Separation of Concerns* (Separação de Preocupações).

### 03. DDD Tático: Um Domain Model Simples para o Cotuba
*   **Objetivo:** Adotar padrões táticos de **Domain-Driven Design (DDD)** para criar um modelo de domínio rico.
*   **Ações:** Substituição do uso de estruturas de dados genéricas e tipos primitivos por classes que representam a linguagem real do negócio (*Linguagem Ubíqua*). Estabelecimento das entidades [Ebook](file:///mnt/c/Users/gabriel.melo/gabriel-melo-fs/dev/projetos/Estudo/unipds/mod-6/modulo5-projeto-cotuba/cotuba/src/main/java/br/com/unipds/Ebook.java) e [Capitulo](file:///mnt/c/Users/gabriel.melo/gabriel-melo-fs/dev/projetos/Estudo/unipds/mod-6/modulo5-projeto-cotuba/cotuba/src/main/java/br/com/unipds/Capitulo.java), bem como a separação dos papéis de *Services* (orquestração de aplicação) e *Repositories* de infraestrutura.

### 04. Dependency Inversion: Gerenciando o Acoplamento no Cotuba
*   **Objetivo:** Aplicar o princípio **DIP (Dependency Inversion Principle)** do SOLID para desacoplar as regras de negócio dos detalhes tecnológicos.
*   **Ações:** Criação de abstrações (interfaces) para proteger o núcleo da aplicação de mudanças na infraestrutura (mecanismos de renderização de markdown e geração de arquivos). Utilização do framework **Weld** como implementação de **CDI (Dependency Injection)** para acoplar as interfaces às implementações concretas em ambiente Java SE.

### 05. Open/Closed: Tornando o Cotuba mais Flexível
*   **Objetivo:** Aplicar o princípio **OCP (Open/Closed Principle)** do SOLID em conjunto com o padrão de projeto **Strategy**.
*   **Ações:** Modelagem dos geradores de e-book como estratégias sob uma interface comum ([GeradorEbook](file:///mnt/c/Users/gabriel.melo/gabriel-melo-fs/dev/projetos/Estudo/unipds/mod-6/modulo5-projeto-cotuba/cotuba/src/main/java/br/com/unipds/GeradorEbook.java)). Uso de recursos avançados do CDI/Weld, como **Qualifiers** (`@FormatoEbookQualifier`) e **Annotation Literals** (`FormatoEbookFilter`), para selecionar dinamicamente em tempo de execução a implementação do formato desejado, eliminando estruturas condicionais (`if/else`) e tornando o sistema altamente extensível para novos formatos.

---

## 🧩 Princípios de Design & Padrões Aplicados

*   **SOLID:**
    *   **SRP:** Classes focadas com um único motivo para serem modificadas.
    *   **OCP:** Facilidade de extensão de novos formatos de e-book (ex: Kindle Mobi) sem alterar o código existente de orquestração.
    *   **DIP:** O núcleo do domínio depende exclusivamente de abstrações, enquanto as implementações de infraestrutura (iText, epublib, commonmark) dependem de tais abstrações.
*   **Strategy Pattern:** Encapsula a geração específica de cada formato sob a abstração de geração de e-book.
*   **Injeção de Dependências (CDI / Weld):** Gerenciamento dinâmico e flexível dos componentes e ciclo de vida da aplicação Java SE através do container Weld SE.

---

## 📂 Estrutura do Projeto

Abaixo está a estrutura organizada do código do projeto após a conclusão das fases de refatoração:

```text
cotuba/
├── src/
│   ├── main/
│   │   ├── java/br/com/unipds/
│   │   │   ├── Main.java                        # Ponto de entrada (Inicializa o container CDI)
│   │   │   ├── CotubaService.java               # Serviço de Aplicação (Orquestra o fluxo)
│   │   │   ├── Ebook.java                       # Domínio: Entidade rica do e-book compilado
│   │   │   ├── Capitulo.java                    # Domínio: Entidade rica representando um capítulo
│   │   │   ├── FormatoEbook.java                # Enum com os formatos suportados (PDF, EPUB)
│   │   │   ├── FormatoEbookQualifier.java       # Anotação Qualifier do CDI
│   │   │   ├── FormatoEbookFilter.java          # Resolve dinamicamente o Qualifier do CDI
│   │   │   ├── GeradorEbook.java                # Abstração de geração (Strategy)
│   │   │   ├── GeradorPDF.java                  # Infra: Geração de PDF via iText (html2pdf)
│   │   │   ├── GeradorEPUB.java                 # Infra: Geração de EPUB via epublib
│   │   │   ├── LeitorOpcoesCLI.java             # Infra: Parser de CLI via Apache Commons-CLI
│   │   │   ├── LeitorPropriedadesEbook.java     # Abstração para carregar metadados
│   │   │   ├── LeitorPropriedadesEbookArquivo.java # Infra: Carrega metadados do properties
│   │   │   ├── RenderizadorMarkdown.java         # Abstração para renderização do Markdown
│   │   │   ├── RenderizadorMarkdownCommonmark.java # Infra: Renderizador via Commonmark
│   │   │   ├── RepositorioMarkdowns.java        # Abstração do repositório de arquivos .md
│   │   │   └── RepositorioMarkdownsDiretorio.java  # Infra: Acessa e gerencia arquivos .md locais
│   │   └── resources/
│   │       └── META-INF/
│   │           └── beans.xml                    # Habilitador de escaneamento de Beans CDI (Weld)
│   └── test/
│       └── java/br/com/unipds/
│           └── MainIntegrationTest.java         # Testes de integração de fluxo completo
```

---

## 🧪 Testes de Integração

O projeto inclui testes de integração em [MainIntegrationTest.java](file:///mnt/c/Users/gabriel.melo/gabriel-melo-fs/dev/projetos/Estudo/unipds/mod-6/modulo5-projeto-cotuba/cotuba/src/test/java/br/com/unipds/MainIntegrationTest.java) que garantem a corretude de toda a esteira do Cotuba. Os cenários cobertos incluem:
*   Geração correta do formato PDF e verificação do conteúdo de texto extraído do PDF gerado.
*   Geração correta do formato EPUB e conferência da tags HTML resultantes do parse do Markdown.
*   Validação de erros de CLI ao receber argumentos inexistentes ou formatos não suportados.
*   Comportamento apropriado na ausência de metadados ou arquivos Markdown no diretório de entrada.

Para rodar todos os testes do projeto, execute:
```bash
mvn test
```

---

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.
