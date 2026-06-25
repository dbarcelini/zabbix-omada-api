# Monitoramento Omada Controller Nativo via API (Zabbix 7.4)

Este template foi desenvolvido para monitorar switches e pontos de acesso (APs) gerenciados por um Omada Controller de forma totalmente nativa através da API, sem a necessidade de scripts externos instalados no sistema operacional do servidor Zabbix. Todo o processo de autenticação e coleta ocorre diretamente dentro do Zabbix utilizando um **Item Mestre do tipo Script (JavaScript)**.

---

## 🚀 Como Funciona a Integração?

O template utiliza um fluxo inteligente e otimizado para evitar requisições desnecessárias ao controller:
1. **Autenticação Dinâmica**: O script realiza o login na Open API do Omada utilizando as credenciais fornecidas nas macros.
2. **Gerenciamento do Token**: O token gerado é armazenado temporariamente. O script realiza a consulta dos dados diretamente. Se o token expirar (código de erro retornado pelo Omada), o próprio script detecta a falha, renova o token automaticamente e refaz a requisição em uma única execução.
3. **Coleta Eficiente**: Uma única requisição HTTP traz um JSON contendo todos os dispositivos do site selecionado. Todos os outros itens e descobertas dependem exclusivamente desse arquivo, reduzindo drasticamente o consumo de banda e processamento do Omada Controller.

---

## 🛠️ Instalação e Configuração

### 1. Criando as Credenciais no Omada Controller
Antes de importar o template no Zabbix, você precisa habilitar a Open API no seu Omada:

1. Acesse o seu servidor Omada.
2. Na barra lateral esquerda, mude para a **Global View**.
3. Vá em **Settings** -> **Platform Integration** -> **Open API**.
4. Clique em **Add New User** (Criar um novo usuário):
   * **Name**: `Zabbix` (ou de sua preferência)
   * **Role**: `Viewer` (Apenas leitura)
5. Copie e guarde o **Client ID** e o **Client Secret** gerados.
6. Na mesma tela, localize a coluna **Action** do usuário criado, clique no ícone do **Olho (View)**. Uma janela se abrirá contendo o **Omada ID** (ID do Controller). Copie este valor.

### 2. Identificando o Site ID
Cada site dentro do Omada possui um identificador único numérico:

1. Na barra lateral esquerda do Omada, selecione o **Site** específico que deseja monitorar.
2. Vá em **Network Config** -> **Site Settings**.
3. Procure pela linha chamada **Inform URL**.
4. O valor numérico que aparece logo após `omadacid=` na URL de exemplo é o seu **Site ID**. Copie este número.

---

## 📥 Importação e Ajuste de Macros no Zabbix

1. Baixe o arquivo `zbx_omada_native_API_v1.0.0.yaml`.
2. No painel do Zabbix, acesse **Data collection** -> **Templates** -> **Import**.
3. Selecione o arquivo e realize a importação.
4. Vincule o template ao Host que representará o seu Omada Controller.
5. Acesse a aba **Macros** do Host (ou do template) e preencha as seguintes variáveis:

| Macro | Descrição | Exemplo de Preenchimento |
| :--- | :--- | :--- |
| `{$OMADA.URL}` | URL de acesso ao Omada Controller com a porta HTTPS | `https://omada.com.br:8043` |
| `{$OMADA.CLIENT.ID}` | Client ID gerado na Open API | `clientIDgeardonoomadaserver3455...` |
| `{$OMADA.CLIENT.SECRET}`| Client Secret gerado na Open API | `senhadoclientIDgeradonoomadas...` |
| `{$OMADA.CONTROLLER.ID}`| Omada ID (ID do Controller obtido na janela de View) | `aaaaaacdbc2f2f04f8454bf1697fdf09` |
| `{$OMADA.SITE.ID}` | ID Numérico do Site obtido no campo Inform URL | `aaaaaa858f2d062e4d703a2d` |
| `{$OMADA.TOKEN}` | **Deixe em branco.** O script gerencia e armazena este token de forma dinâmica. | *Ficará vazio* |

---

## 🔍 Estrutura do Monitoramento

### Itens Globais (Mestre e Totais)
* **Omada: Dados dos Dispositivos** (Item Mestre - Tipo Script): Centraliza a requisição JSON de todos os equipamentos.
* **AP Total** (Item Dependente): Quantidade total de Access Points no site.
* **Total Switch** (Item Dependente): Quantidade total de Switches no site.

### Regra de Descoberta Automática (LLD)
* **Discovery Omada Devices**: Varre o JSON do item mestre e cria os itens específicos para cada Switch e AP encontrado utilizando as macros de descoberta `{#NAME}`, `{#IP}` e `{#TYPE}`.

#### Itens Dependentes Criados por Descoberta:
* **`{#NAME}` Firmware**: Versão atual do firmware do dispositivo.
* **`{#NAME}` IP**: Endereço IP do dispositivo na rede.
* **`{#NAME}` Model**: Modelo de hardware do equipamento.
* **`{#NAME}` Status**: Código numérico de status vindo da API.
* **`{#NAME}` Uptime**: Tempo de atividade convertido automaticamente para segundos (com suporte a strings no formato `X day X h X m X s`).

---

## 🚨 Triggers (Gatilhos) Gerados

As triggers são associadas dinamicamente a cada dispositivo descoberto:

| Nome da Trigger | Severidade | Condição de Disparo |
| :--- | :--- | :--- |
| **`{#NAME} Status Down!`** | **ALTA** | Disparada imediatamente se o status retornado do dispositivo for diferente de `1` (Online). |
| **`{#NAME} reiniciou! Uptime menor que 10min`** | **MÉDIA** | Disparada se o tempo de atividade do dispositivo for inferior a 600 segundos (10 minutos). |

---

## 📊 Gráficos Disponíveis
* **Omada: Device Status**: Gráfico  do status do dispositivo `1` (Online).

---

## 🧑‍💻 Autoria e Créditos
* **Versão**: 1.0.0 (2026-06-10)
* **Desenvolvedor**: Daniel Barcelini (Apoio: Gemini)
