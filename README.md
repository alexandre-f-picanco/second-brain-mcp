# Second Brain · Ponto de Fuga / MCP portátil


**Autor:** Alexandre F. Picanço · investigação em Média-Arte Digital.


Protótipo autónomo para assistentes que suportam servidores MCP locais (transporte stdio). Usa o mesmo formato JSON e funções de memória do [Second Brain](https://tools.secondbrain.alexandrepicanco.pt/). Sem conta adicional, dependências npm, API key ou chamadas de inferência feitas pelo servidor. O modelo usado pelo cliente mantém os seus próprios limites/custos.


## Instalação (computador)
1. Instala Node.js 22 ou posterior.
2. Descarrega o [pacote completo v0.2.1](Second-Brain-MCP-Portatil-Licenciado.zip) (inclui código-fonte e configuração) e descompacta-o numa pasta fixa.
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


## Memória multimodal e leitura crítica
- `registar_decisao`: associa um excerto literal a uma decisão e a estados antes/depois (imagem, som, vídeo, código, modelo 3D ou dados), com origem, versão, data e contexto. Quando o artista indica um ficheiro local autorizado, calcula SHA-256 até 20 MB; pode incorporar uma imagem PNG/JPEG/WebP até 400 000 bytes, apenas a pedido. Os originais ficam no computador. Um SHA fornecido sem ficheiro não é verificado.
- `explorar_relacoes`: recupera candidatos textuais, critérios criativos, macrorrelações culturais e coincidências de ficheiros. Cada relação tem evidência de fontes distintas. `rever_relacao` preserva a leitura e a decisão do artista sobre ela, incluindo recusas e reformulações.
- `pesquisar_memoria` também recupera nomes, modalidades, datas, versões, identificadores e contexto de vestígios multimodais; os resultados distinguem metadados dos excertos de conversa.
- As relações são propostas por regras locais, não interpretação autónoma de áudio, vídeo ou imagens. A comparação visual de imagens incorporadas, o grafo e a escultura continuam disponíveis após importar o mapa no site.

Para atualizar uma instalação anterior, descompacta a v0.2.1 na pasta do plugin (ou aponta o cliente para a nova pasta). Mantém a pasta privada de dados indicada acima e faz uma cópia dos mapas antes da atualização.

## Método
Mantém a fonte literal e distingue a decisão humana da proposta do assistente, a evidência da interpretação. As sete fases seguem a a/r/cografia de Pedro Alves da Veiga (https://doi.org/10.34623/y2yd-0x57); a/r/mografia investiga a mediação do processo criativo. O trabalho de Andrej Karpathy sobre [LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) inspira a manutenção incremental e a verificação de ligações. Cecília Almeida Salles (2006), *Redes da criação*, fundamenta a leitura processual das relações entre referências culturais e decisões criativas; Fayga Ostrower (2001) sustenta a atenção a critérios de seleção. A auditoria neste protótipo é estrutural; não prova relações causais nem substitui interpretação artística.


## Licenciamento e propostas comerciais


Copyright 2026 Alexandre F. Picanço. O código é disponibilizado nos termos da [PolyForm Noncommercial 1.0.0](LICENSE.md), com conservação do [aviso de autoria](NOTICE). A licença permite usos, modificações e distribuição nos limites das suas condições, incluindo os fins não comerciais e as organizações nela previstas. A disponibilização do código não concede direitos irrestritos de exploração comercial.


Para uma utilização comercial fora dessas condições, ou uma proposta de parceria ou aquisição de direitos, contacta Alexandre F. Picanço através de [Ponto de Fuga](https://www.alexandrepicanco.pt/) para negociar uma licença separada.


## Estado


Distribuição experimental v0.2.1 com 15 ferramentas MCP, alinhada com os campos e detetores locais de memória multimodal e macrorrelações do Second Brain v51, ainda não validada numa instalação independente. Licença: [PolyForm Noncommercial 1.0.0](LICENSE.md). Nenhum projeto, conversa ou credencial pessoal acompanha o pacote.
