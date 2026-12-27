# Second Brain · Ponto de Fuga / MCP portátil

**Autor:** Alexandre F. Picanço · investigação em Média-Arte Digital.

Protótipo autónomo para assistentes que suportam servidores MCP locais (transporte stdio). Usa o mesmo formato JSON e funções de memória do [Second Brain](https://tools.secondbrain.alexandrepicanco.pt/). Sem conta adicional, dependências npm, API key ou chamadas de inferência feitas pelo servidor. O modelo usado pelo cliente mantém os seus próprios limites/custos.

## Instalação (computador)
1. Instala Node.js 22 ou posterior.
2. Descarrega o [pacote completo v0.1.0](Second-Brain-MCP-Portatil-Licenciado.zip) (inclui código-fonte, configuração e testes) e descompacta-o numa pasta fixa.
3. Configura no teu cliente MCP local um servidor `second-brain`, com o seguinte esquema (substitui o caminho absoluto pela localização real):

```json
{
  "mcpServers": {
    "second-brain": {
      "command": "node",
      "args": ["/caminho/absoluto/second-brain-mcp-portable/server/index.mjs"]
    }
  }
}
```

Para Codex, a documentação oficial de [MCP](https://learn.chatgpt.com/docs/extend/mcp) também descreve `codex mcp add second-brain -- node /caminho/absoluto/second-brain-mcp-portable/server/index.mjs` e a configuração do ChatGPT Desktop. A configuração concreta pode variar pelo cliente; o ficheiro `mcp.json` incluído destina-se a clientes compatíveis com o formato Agent Plugins. Em clientes Codex/ChatGPT Desktop que suportem plugins locais, o pacote pode ser configurado para executar o processo no computador. Não foi instalado nem aprovado no catálogo público ChatGPT.

## Uma memória, vários assistentes
O arquivo é gravado em `~/.second-brain/maps/` de cada utilizador do sistema operativo. Todos os clientes usados pelo mesmo utilizador partilham a pasta, se a configuração for a mesma. Opcionalmente define `SECOND_BRAIN_DATA_DIR` para uma pasta própria autorizada. Mantém essa pasta privada, fora de repositórios públicos. O servidor não consulta histórico externo; só recebe entradas que o assistente envia. Não exponhas este processo como um servidor de rede, pois o isolamento é feito pelo sistema operativo.

Funções disponíveis incluem criar/listar mapas, guardar diálogos, procurar memória, rastrear decisões, propor ligações, verificar proveniência e auditar memória. A ferramenta `exportar_mapa` indica o ficheiro JSON existente para importar no site, onde podes visualizar grafo e escultura. **Não existe sincronização automática entre a instalação local e o site hospedado.** Não confundir esta distribuição com a publicação no catálogo OpenAI. Não é compatível com assistentes que não suportem MCP local e não funciona apenas por abrir o GitHub ou no ChatGPT móvel.

## Método
Mantém a fonte literal e distingue a decisão humana da proposta do assistente, a evidência da interpretação. As sete fases seguem a a/r/cografia de Pedro Alves da Veiga (https://doi.org/10.34623/y2yd-0x57); a/r/mografia investiga a mediação do processo criativo. O trabalho de Andrej Karpathy sobre [LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) inspira a manutenção incremental e a verificação de ligações. A auditoria neste protótipo é estrutural; não prova relações causais nem substitui interpretação artística.

## Testes
Executa `python test.py` (Python 3 e Node.js). O ensaio cria apenas dados fictícios em pastas temporárias e verifica comunicação JSON-RPC, partilha entre dois processos e isolamento de uma terceira pasta.

## Licenciamento e propostas comerciais

Copyright 2026 Alexandre F. Picanço. O código é disponibilizado nos termos da [PolyForm Noncommercial 1.0.0](LICENSE.md), com conservação do [aviso de autoria](NOTICE). A licença permite usos, modificações e distribuição nos limites das suas condições, incluindo os fins não comerciais e as organizações nela previstas. A disponibilização do código não concede direitos irrestritos de exploração comercial.

Para uma utilização comercial fora dessas condições, ou uma proposta de parceria ou aquisição de direitos, contacta Alexandre F. Picanço através de [Ponto de Fuga](https://www.alexandrepicanco.pt/) para negociar uma licença separada. Não existe tarifa ou percentagem automática nem autorização comercial implícita.

## Estado

Distribuição experimental v0.1.0, testada localmente com 12 ferramentas por JSON-RPC; ainda não testada numa instalação real de outro cliente. Licença: [PolyForm Noncommercial 1.0.0](LICENSE.md). Nenhum projeto, conversa ou credencial pessoal acompanha o pacote.
