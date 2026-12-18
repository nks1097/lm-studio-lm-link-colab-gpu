# LM Studio + LM Link + Google Colab GPU

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nks1097/lm-studio-lm-link-colab-gpu/blob/main/LM_Studio_LM_Link_Colab_GPU.ipynb)
[![Download .ipynb](https://img.shields.io/badge/Download-.ipynb-2ea44f.svg)](https://github.com/nks1097/lm-studio-lm-link-colab-gpu/releases/download/v1.0.0/LM_Studio_LM_Link_Colab_GPU.ipynb)
[![Python](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/)
[![LM Studio](https://img.shields.io/badge/LM_Studio-llmster_%2B_lms_CLI-6B4FBB.svg)](https://lmstudio.ai/)
[![Hugging Face](https://img.shields.io/badge/Hugging_Face-GGUF_Models-FFD21E.svg?logo=huggingface&logoColor=black)](https://huggingface.co/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

### Execute modelos GGUF utilizando a GPU do Google Colab e conecte-os ao LM Studio Desktop pelo LM Link

Este projeto disponibiliza um notebook desenvolvido em Python para instalar e executar modelos de inteligência artificial no formato GGUF utilizando os recursos de GPU do Google Colab, permitindo acessar esses modelos remotamente pelo LM Studio Desktop através do LM Link.

▶️ **[Clique aqui para assistir ao vídeo completo no Google Drive Assiste em Full Hd (1080P)](https://drive.google.com/file/d/1F_gMXWVkiykM-L_cPY2tywDkPNU7-jxf/view?usp=drive_link)**

A proposta é utilizar o poder computacional disponibilizado pelo Google Colab para executar modelos de linguagem que podem exigir mais recursos de hardware do que os disponíveis em um computador pessoal.

Com esse procedimento, o modelo é baixado do Hugging Face, instalado no ambiente remoto do Google Colab e executado utilizando a GPU disponibilizada pela sessão. O LM Studio Desktop, instalado no computador do usuário, funciona como interface para acessar o dispositivo remoto e utilizar o modelo.

O notebook foi desenvolvido para ser genérico e reutilizável. Cada usuário pode escolher seu próprio repositório do Hugging Face, selecionar a quantização desejada, baixar modelos GGUF, configurar o contexto e gerenciar os modelos instalados sem precisar modificar manualmente os identificadores internos da CLI do LM Studio.

[![Download Notebook (.ipynb)](https://img.shields.io/badge/Download_Notebook-.ipynb-2ea44f?style=for-the-badge&logo=jupyter&logoColor=white)](https://github.com/nks1097/lm-studio-lm-link-colab-gpu/releases/download/v1.0.0/LM_Studio_LM_Link_Colab_GPU.ipynb)

> **Acesso rápido:**
> - **Baixar direto (.ipynb):** [Clique aqui para baixar `LM_Studio_LM_Link_Colab_GPU.ipynb`](https://github.com/nks1097/lm-studio-lm-link-colab-gpu/releases/download/v1.0.0/LM_Studio_LM_Link_Colab_GPU.ipynb)
> - **Abrir no Google Colab:** [Abrir diretamente no Colab](https://colab.research.google.com/github/nks1097/lm-studio-lm-link-colab-gpu/blob/main/LM_Studio_LM_Link_Colab_GPU.ipynb)
> - **Visualizar código no GitHub:** [`LM_Studio_LM_Link_Colab_GPU.ipynb`](LM_Studio_LM_Link_Colab_GPU.ipynb)

---

## 1. Objetivo do projeto

O objetivo é permitir que qualquer pessoa com acesso ao Google Colab e ao LM Studio possa utilizar modelos GGUF remotamente, aproveitando os recursos computacionais disponibilizados pelo ambiente do Colab.

Normalmente, para executar modelos grandes localmente, é necessário possuir uma GPU com memória suficiente para armazenar os pesos do modelo, além de memória RAM disponível para o contexto, cache e demais operações da inferência.

Com este projeto, parte dessa infraestrutura passa a ser fornecida pelo Google Colab.

O notebook automatiza as principais operações necessárias para configurar o ambiente remoto, incluindo:

- Instalação do serviço LM Studio em modo headless (`llmster`).
- Instalação e configuração da CLI `lms`.
- Inicialização do serviço remoto.
- Autenticação da conta LM Studio.
- Ativação do LM Link.
- Consulta de repositórios no Hugging Face.
- Identificação de arquivos GGUF disponíveis.
- Seleção de quantizações.
- Download de modelos e arquivos divididos em shards.
- Importação dos modelos para o catálogo do LM Studio.
- Seleção automática dos modelos instalados.
- Carregamento e descarregamento de modelos.
- Configuração do tamanho do contexto.
- Verificação de memória, armazenamento e conexão.
- Gerenciamento dos arquivos baixados pelo notebook.

A intenção é centralizar essas operações em um único notebook, com instruções em português e execução organizada por etapas.

---

## 2. Como funciona a arquitetura

O funcionamento utiliza três componentes principais:

**Google Colab**

É o ambiente remoto onde o serviço LM Studio é instalado e onde o modelo GGUF é carregado para execução. A GPU, a memória RAM e o armazenamento disponíveis dependem dos recursos atribuídos à sessão do Colab.

**LM Studio / llmster**

É o serviço responsável por reconhecer, carregar, descarregar e executar os modelos GGUF no ambiente remoto. A CLI `lms` permite controlar esse serviço por meio de comandos.

**LM Studio Desktop + LM Link**

É a interface instalada no computador pessoal. O LM Link permite conectar o computador à instância remota do Colab, possibilitando acessar os modelos disponibilizados pelo dispositivo remoto.

### Fluxo de funcionamento

1. O usuário inicia o notebook no Google Colab.
2. O notebook instala o serviço LM Studio.
3. O usuário autentica a sessão remota.
4. O LM Link é habilitado.
5. O notebook consulta o Hugging Face e identifica os arquivos GGUF.
6. O usuário escolhe o modelo e a quantização.
7. Os arquivos são baixados para o armazenamento do Colab.
8. O modelo é importado e registrado no LM Studio remoto.
9. O modelo é carregado na memória da GPU e/ou RAM.
10. O LM Studio Desktop localiza o dispositivo remoto pelo LM Link.
11. O usuário utiliza o modelo remotamente através do LM Studio Desktop.

**Importante:** a inferência acontece no ambiente do Google Colab. O LM Studio Desktop funciona como cliente para acessar o modelo remoto. O computador pessoal não precisa armazenar os pesos do modelo que está sendo executado no Colab.

---

## 3. Requisitos necessários

Antes de executar o notebook, é necessário possuir:

- Uma conta Google com acesso ao Google Colab.
- Uma sessão do Google Colab com GPU NVIDIA disponível.
- LM Studio Desktop instalado no computador.
- Uma conta LM Studio.
- Acesso ao recurso LM Link na conta utilizada.
- Um repositório do Hugging Face contendo modelos no formato GGUF.
- Espaço em disco suficiente para armazenar os arquivos do modelo.

### Sobre a GPU do Google Colab

O tipo de GPU disponibilizado depende da conta, do plano e da disponibilidade de recursos do Google.

O notebook não exige um modelo específico de GPU, mas a capacidade de executar determinado modelo depende diretamente da memória disponível e dos recursos computacionais da sessão.

Modelos maiores podem exigir uma combinação de VRAM e RAM do sistema, dependendo do backend, do offload de camadas e das configurações de carregamento.

---

## 4. Instalação e configuração do LM Studio

O notebook instala o serviço LM Studio em modo headless, utilizando o `llmster`.

Esse modo permite executar o serviço sem precisar abrir uma interface gráfica dentro do Google Colab.

A instalação também disponibiliza a CLI `lms`, utilizada para controlar o serviço remotamente.

Entre os comandos utilizados estão:

- `lms daemon up`: inicia o serviço LM Studio.
- `lms login`: inicia o processo de autenticação.
- `lms link enable`: habilita o LM Link.
- `lms link status`: consulta o estado do LM Link.
- `lms ls`: apresenta os modelos reconhecidos pelo LM Studio.
- `lms load`: carrega um modelo.
- `lms ps`: apresenta os modelos atualmente carregados.
- `lms unload`: descarrega modelos da memória.

A utilização da CLI permite automatizar operações que normalmente seriam realizadas pela interface gráfica.

---

## 5. Autenticação e conexão pelo LM Link

A autenticação utiliza o fluxo oficial da CLI do LM Studio.

O notebook executa o comando `lms login`, que apresenta um endereço ou código para autorizar a sessão.

O usuário deve:

1. Aguardar a apresentação do link ou código de autenticação.
2. Abrir o endereço no navegador do computador ou celular.
3. Entrar na conta LM Studio ou criar uma conta.
4. Autorizar a sessão remota conforme as instruções apresentadas.
5. Retornar ao Google Colab e aguardar a conclusão da autenticação.

Depois da autenticação, o notebook habilita o LM Link e consulta o estado da conexão.

Para que a comunicação funcione, o LM Studio Desktop também deve estar autenticado na mesma conta e com acesso ao recurso LM Link.

A disponibilidade do LM Link depende das condições e permissões da conta LM Studio.

**Segurança:** nunca publique códigos de autenticação, links temporários de pareamento ou informações privadas da sua conta.

---

## 6. Download de modelos pelo Hugging Face

Uma das principais funcionalidades do notebook é permitir que cada usuário escolha livremente o repositório GGUF que deseja utilizar.

Não existe um identificador de modelo fixo no código.

Na etapa de seleção, o usuário informa o identificador do repositório no formato:

`autor/nome-do-repositorio`

Também pode informar a URL completa do Hugging Face.

O notebook consulta os arquivos disponíveis no repositório e apresenta uma lista dos arquivos GGUF encontrados.

O usuário escolhe o arquivo desejado digitando o número correspondente na lista.

### Repositórios públicos e privados

Para repositórios públicos, não é necessário informar um token Hugging Face.

Para repositórios privados ou com acesso condicionado (*gated*), é necessário informar um token com permissão de leitura e possuir autorização para acessar os arquivos.

O token é solicitado durante a execução e não precisa ficar gravado no código do notebook.

### Seleção de quantizações

O usuário pode escolher entre as quantizações disponibilizadas pelo autor do repositório.

Alguns exemplos comuns:

- `Q2_K`
- `Q3_K_S`
- `Q3_K_M`
- `Q4_0`
- `Q4_K_M`
- `Q5_K_M`
- `Q6_K`
- `Q8_0`
- `IQ2_XS`
- `IQ3_S`
- `IQ4_XS`

Cada quantização apresenta diferenças de tamanho, consumo de memória e qualidade.

Em geral, quantizações menores reduzem o espaço ocupado e a memória necessária para carregar o modelo, enquanto quantizações maiores preservam mais informações dos pesos, mas exigem mais recursos.

A disponibilidade de cada quantização depende do repositório escolhido.

---

## 7. Modelos divididos em shards

Alguns modelos GGUF são distribuídos em vários arquivos, chamados de shards.

Um exemplo de nomenclatura:

- `modelo-00001-of-00002.gguf`
- `modelo-00002-of-00002.gguf`

Esses arquivos representam partes de um único modelo. Não são modelos independentes.

O notebook identifica os arquivos correspondentes e realiza o download de todas as partes necessárias.

É fundamental manter todos os shards na mesma pasta e preservar seus nomes originais.

A etapa de importação também verifica a disponibilidade dos arquivos e cria os links simbólicos necessários no diretório de destino do LM Studio.

Antes de carregar um modelo dividido, é necessário confirmar que todas as partes estão disponíveis e que o LM Studio reconhece o modelo no catálogo.

---

## 8. Importação dos modelos no LM Studio

Depois do download, o notebook realiza a importação do GGUF no ambiente remoto.

Para evitar a duplicação de arquivos grandes, a importação utiliza links simbólicos quando suportados pela CLI.

Isso permite que o arquivo original permaneça na pasta de download enquanto o LM Studio utiliza uma referência para acessá-lo.

No caso de modelos divididos em shards, todos os arquivos precisam estar acessíveis no diretório de destino.

A etapa de importação verifica:

- Existência do arquivo principal.
- Existência dos demais shards.
- Integridade dos caminhos dos links simbólicos.
- Disponibilidade dos arquivos no diretório do LM Studio.
- Reconhecimento do modelo pelo catálogo LLM.

Uma distinção importante: **um arquivo existir no disco não significa necessariamente que o LM Studio já o reconheceu como modelo instalado.**

Por esse motivo, o notebook consulta o catálogo utilizando:

`lms ls --llm --json`

O modelo precisa aparecer nessa listagem antes de avançar para o carregamento.

O comportamento da importação pode variar conforme a versão da CLI. Caso a importação não registre o modelo, consulte `lms import --help` na versão instalada.

---

## 9. Seleção e carregamento dos modelos

Depois da importação, o notebook consulta os modelos reconhecidos pelo LM Studio e apresenta uma lista suspensa.

O usuário não precisa escrever manualmente o `modelKey`.

O notebook utiliza os identificadores retornados pela CLI para selecionar o modelo correto.

Após escolher o modelo, o usuário pode configurar o contexto.

### Configuração do contexto

O contexto representa a quantidade de tokens que o modelo pode considerar durante a conversa.

O notebook permite informar o valor desejado.

- Campo vazio: utiliza a configuração padrão do modelo.
- Valor numérico: solicita o tamanho de contexto informado.
- Valor inválido: a operação deve ser interrompida para evitar uma configuração incorreta.

O tamanho máximo aceito depende da arquitetura, do modelo, do backend e dos recursos disponíveis.

Um contexto maior pode aumentar significativamente o consumo de memória, especialmente por causa do cache KV.

O comando utilizado para carregar o modelo é baseado em:

`lms load modelKey`

Quando o usuário informa um contexto, o notebook também utiliza a opção `--context-length`.

---

## 10. Utilização pelo LM Studio Desktop

Depois que o modelo estiver carregado no ambiente remoto, o usuário poderá acessá-lo pelo LM Studio Desktop.

Para isso:

1. Mantenha o runtime do Google Colab conectado.
2. Confirme que o serviço LM Studio está ativo.
3. Confirme que o modelo aparece como carregado.
4. Abra o LM Studio Desktop no computador.
5. Entre na mesma conta utilizada no Colab.
6. Acesse a área de dispositivos remotos/LM Link.
7. Localize a sessão remota correspondente ao Colab.
8. Selecione o modelo remoto disponível.

Os nomes e a disposição dos menus podem mudar conforme a versão do LM Studio Desktop.

### Sobre localhost e API

O endereço `localhost` representa sempre a máquina onde o serviço está sendo executado.

Assim:

- `localhost` no Google Colab representa o ambiente remoto.
- `localhost` no computador representa o próprio computador.

O LM Link permite a integração dos dispositivos, mas não transforma automaticamente o endereço local de uma máquina no endereço local da outra.

Se utilizar a API local do LM Studio no computador, o servidor deve ser iniciado no próprio computador, conforme a documentação da versão instalada.

---

## 11. Gerenciamento de memória e armazenamento

O notebook inclui uma interface visual para facilitar o gerenciamento dos modelos e arquivos baixados.

O painel permite consultar os modelos carregados, os modelos instalados e as pastas de download criadas pelo notebook.

### Descarregar modelos

Descarregar um modelo encerra sua sessão de inferência e libera a memória que estava sendo utilizada.

Isso não significa que o arquivo GGUF será excluído do armazenamento.

O notebook disponibiliza controles para solicitar o descarregamento de modelos, inclusive de todos os modelos carregados.

### Excluir arquivos baixados

O painel também permite selecionar uma pasta de modelo e excluí-la do diretório utilizado pelo notebook.

A operação exige uma confirmação digitada pelo usuário.

A exclusão é permanente para a pasta selecionada.

Antes de excluir:

- Descarregue o modelo correspondente.
- Confira o nome da pasta.
- Confira o tamanho apresentado.
- Certifique-se de que não pretende utilizar novamente aqueles arquivos.

Como a importação pode utilizar links simbólicos, excluir a pasta original pode deixar uma referência quebrada no catálogo do LM Studio. A remoção do download não equivale necessariamente à remoção de todos os registros internos do LM Studio.

---

## 12. Armazenamento persistente com Google Drive

O armazenamento padrão do Colab utiliza o diretório `/content`.

Esse espaço é temporário e pode ser apagado quando a sessão termina.

O notebook também apresenta uma opção de montagem do Google Drive para quem deseja manter os modelos armazenados entre sessões.

O usuário pode configurar a pasta de destino para uma localização dentro de:

`/content/drive/MyDrive/`

O armazenamento pelo Drive é opcional.

É importante considerar que o desempenho de leitura e escrita pode ser diferente do disco local do Colab, especialmente com modelos grandes.

---

## 13. Solução de problemas

### O LM Link não conecta

Verifique se os dois dispositivos estão autenticados na mesma conta e se a conta possui acesso ao LM Link.

### O Hugging Face não encontra arquivos GGUF

Confira se o repositório realmente contém arquivos `.gguf`. Repositórios que disponibilizam somente arquivos Safetensors não são diretamente compatíveis com o fluxo de download deste notebook.

### O download falha

Verifique o espaço disponível, a conexão e as permissões do repositório. Para repositórios privados ou gated, confira o token e a autorização.

### Erro Target file already exists

Esse erro indica que o destino da importação já existe.

Isso não significa necessariamente que o modelo esteja registrado corretamente no catálogo. Execute a consulta `lms ls --llm --json` para verificar.

### Erro Failed to load GGUF split

Esse erro normalmente indica que o carregador não encontrou uma das partes do modelo dividido.

Confira se todos os shards foram baixados, se possuem os nomes originais e se estão disponíveis no diretório de destino do LM Studio.

### O modelo não aparece na lista de modelos

Verifique a saída de `lms ls --llm --json`.

Um link simbólico existente não garante que o modelo esteja indexado pelo LM Studio. Se não aparecer no catálogo, consulte as opções disponíveis em `lms import --help`.

### Erro de memória ao carregar

O tamanho do arquivo GGUF não corresponde exatamente à memória necessária para executar o modelo.

Também é necessário considerar:

- Memória utilizada pelos pesos.
- Cache KV.
- Contexto configurado.
- Memória adicional do backend.
- Camadas carregadas na GPU.
- Recursos utilizados pelo próprio sistema.

Se ocorrer falta de memória, tente uma quantização menor, reduza o contexto ou ajuste o offload de acordo com os recursos disponíveis.

---

## 14. Limitações e considerações

Este projeto depende de serviços externos e dos recursos disponíveis no momento da execução.

O Google Colab pode alterar a disponibilidade de GPUs, a quantidade de memória, o espaço em disco e a duração das sessões.

O LM Studio pode atualizar sua CLI, modificando opções e comportamentos dos comandos.

O Hugging Face também pode aplicar limites de download, autenticação ou restrições de acesso aos repositórios.

Por isso, o notebook foi organizado para apresentar mensagens de erro e verificações em cada etapa, mas não pode garantir que qualquer modelo seja compatível com qualquer GPU ou versão da CLI.

A compatibilidade final depende da arquitetura do GGUF, da quantização, do backend e dos recursos disponíveis.

---

## 15. Referências oficiais

- LM Studio: https://lmstudio.ai/
- Documentação da CLI: https://lmstudio.ai/docs/cli
- LM Link: https://lmstudio.ai/docs/developer/core/lmlink
- Dispositivos LM Link: https://lmstudio.ai/docs/lmlink/basics/add-device
- Hugging Face: https://huggingface.co/
- Documentação Hugging Face Hub: https://huggingface.co/docs/huggingface_hub
- Google Colab: https://colab.research.google.com/

---

## 16. Aviso e responsabilidade

Este projeto é independente, comunitário e disponibilizado para fins educacionais e experimentais.

Não possui vínculo oficial, patrocínio ou endosso do LM Studio, Google ou Hugging Face.

O usuário é responsável por respeitar as licenças, os termos de uso e as condições de acesso dos modelos utilizados.

Não compartilhe tokens, códigos de autenticação, credenciais ou informações privadas no GitHub.

**Contribuições, sugestões e melhorias são bem-vindas.**

---

## Licença

Distribuído sob a licença **MIT**. Consulte o arquivo [LICENSE](LICENSE) para mais informações.
