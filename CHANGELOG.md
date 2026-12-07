# Histórico de distribuição

## 0.36.2 — 07/12/2026

Corrigida a edição de provedor e modelo nas tarifas: o vínculo anterior é desativado e uma nova vigência é criada, com confirmação para destino já cadastrado. Validação de provedor/modelo/fonte, desativação sem apagar histórico e correção auditada das inconsistências reconhecidas, incluindo GPT-5.6 Luna com preços oficiais verificados.

Custos e chamadas anteriores não são recalculados. Tarifas manuais coerentes, alinhamentos, geometrias, revisões humanas e proteção de alterações não salvas preservados. Testes pertinentes nos fontes, nos módulos de contabilização dos executáveis finais e na interface aprovados. Manuais e Ajuda sincronizados; atualização e recuperação desde a 0.36.1 verificadas nas duas edições. Instaladores completos permanecem locais.

## 0.36.1 — 07/12/2026

Salvar uma ocorrência nova ou editada preserva os filtros de exibição escolhidos na revisão, na RGB e na térmica. Pointer e BBox não são reativados automaticamente. Alinhamentos, geometrias e revisões humanas preservados.

Testes pertinentes aprovados, manuais e Ajuda sincronizados. Atualização e recuperação desde a 0.36.0 verificadas nas duas edições. Incrementais assinados, manuais e integridade; instaladores completos permanecem locais.

## 0.36.0 — 07/12/2026

Consumo de IA por chamada, estimativas de custo com tarifas e conversão versionadas, comparação oficial antes de aplicar e inventário controlado de armazenamento. Primeira reclassificação de Anomalia térmica da IA sem justificativa obrigatória; mudanças seguintes mantêm a exigência e o histórico. Alinhamentos, revisões humanas e documentos preservados.

Configure cotação, spread e IOF em Consumo e custos. Métricas antigas ausentes não equivalem a zero. Atualização e recuperação desde a 0.35.2 verificadas nas duas edições. Pacotes incrementais assinados, manuais e integridade; instaladores completos permanecem locais.

## 0.35.2 — 04/12/2026

Correção do cabeçalho de Cadastro: estilos de navegação compartilhados, tipografia das ações consistente e status real consultado automaticamente. Falhas da consulta são indicadas e permitem nova tentativa nos indicadores. O formulário permanece disponível e a consulta não salva nem descarta campos.

Proteção das alterações não salvas preservada. Alinhamentos, geometrias, revisões humanas, relatórios e laudos mantidos. Não inclui otimização geral da saída do Cadastro.

Validação: 300 testes nos fontes e 300 com módulos compilados, 14 suítes JavaScript, comparação visual/responsiva e navegação isolada. Seis manuais e Ajuda sincronizados; 189 páginas renderizadas e conferidas. Atualização/recuperação integral **0.35.1 → 0.35.2 → 0.35.1** em Standard e Parceiro. Atualizador inalterado; assinaturas, inventários e conteúdo de todos os incrementais verificados. Instaladores completos mantidos localmente.

## 0.35.1 — 04/12/2026

Padronização das inspeções e comunicação da cobertura da projeção térmica.

- Cabeçalho compartilhado pelas seis abas; Etapas da inspeção em caixa separada no Resumo.
- Aba **Informações complementares**, preservando campos, galeria de até três fotos e links existentes.
- Rodapé institucional consistente nas páginas, com identidade white label configurada.
- Cobertura do alinhamento automático visível na térmica: limite verde tracejado, parte da máscara fora da área em vermelho e código legível da ocorrência. Atalho para referências manuais ao redor da região.
- Recalcular exige nova conferência do conjunto e conserva o histórico. Consultar a cobertura não altera geometrias, aprovações ou critérios de inclusão nos documentos.

A otimização da demora ao sair do Cadastro foi adiada. A proteção dos rascunhos permanece. Alinhamentos antigos sem domínio salvo e origens desatualizadas não mostram a cobertura automática.

Validação: 296 testes Python nos fontes e módulos compilados, 13 suítes JavaScript e conferência da navegação em ambiente isolado. Seis manuais e Ajuda sincronizados; 187 páginas renderizadas e revisadas. Atualização/recuperação integral **0.35.0 → 0.35.1 → 0.35.0** em Standard e Parceiro. Atualizador inalterado, sem repetir a matriz histórica integral. Pacotes assinados e integridade conferidos; instaladores completos mantidos localmente.

## 0.35.0 — 04/12/2026

Termografia Quantitativa e Contornos Térmicos Assistidos, com revisão profissional.

- Novo **Estudo térmico · ΔT e contornos** na revisão: região analisada e referência revisável, temperaturas e ΔT assinado, parâmetros efetivos, salvamento pendente, validação identificada e histórico.
- Leitura local de R-JPEG DJI compatíveis pelo SDK incluído. Apresentações 640 × 512 e 1280 × 1024, com matriz radiométrica nativa identificada separadamente. Imagens comuns mantêm análise qualitativa; não se estimam temperaturas pelas cores ou pela RGB.
- Comparação de contornos amplos e locais em múltiplas escalas, com IoU, proporção de área e estabilidade. O profissional escolhe e edita a região. Adicionar uma marcação é uma ação explícita, pendente de revisão, sem substituir geometrias existentes.
- Relatório e laudo incluem estudos atuais validados nas respectivas seleções elegíveis, com figura térmica A/R, resultados, parâmetros e procedência. Sobreposição transparente e projeções térmicas existentes permanecem independentes.
- Alinhamentos, máscaras e revisões manuais preservados. Alterações de origem invalidam a atualidade da medição; conflitos de gravação são recusados e rascunhos recebem proteção de saída.

Use o R-JPEG original. A ampliação visual não aumenta a resolução radiométrica; recortes com a mesma proporção não são autenticados pela checagem de dimensões. Referência e parâmetros exigem conferência. Estabilidade não é probabilidade de dano; ΔT não tem limiar diagnóstico universal. A RGB serve à localização, não à medição de temperatura. SAM2 continua desligado por padrão. Não há recuperação automática de rascunhos após falha do computador.

Validação: 292 testes Python nos fontes e nos módulos compilados, 13 suítes JavaScript, dez R-JPEG reais e leitura das duas resoluções nos executáveis das duas edições. Fluxos e layouts conferidos em dados isolados. Seis manuais e Ajuda sincronizados; 187 páginas renderizadas e verificadas. Atualização e recuperação integral **0.34.5 → 0.35.0 → 0.34.5** aprovadas em Standard e Parceiro.

Incrementais assinados para 62 versões de origem por edição. Assinaturas, inventários e conteúdo dos ZIPs conferidos. Atualizador inalterado; bases históricas não receberam repetição da matriz integral de recuperação. Instaladores completos compilados e mantidos localmente.

Atualize pela ferramenta da própria edição, após salvar o trabalho e preparar o backup operacional. Não troque de edição durante a atualização.


## 0.34.5 — 04/12/2026

Proteção de alterações não salvas e ajustes de interface e navegação.

- A revisão pede confirmação antes de sair com campos alterados, inclusive em ocorrências fora da seleção visível. Salvar uma ocorrência preserva os rascunhos das demais; sair não salva nem aprova automaticamente.
- Cadastros e configurações protegidos mantêm a tela aberta quando há nova edição durante o envio, orientando salvar novamente. Falhas mantêm os campos para nova tentativa.
- Campos técnicos adaptados à largura do painel, mantendo a fonte; filtros e cabeçalhos da lista de inspeções permanecem acessíveis durante a rolagem.
- Navegação da inspeção e ações de retorno padronizadas; operadores inativos já vinculados recebem identificação explícita, preservando o histórico.
- Na edição Standard, a seleção de inspeções para treinamento diferencia empreendimentos homônimos por torre, cliente e identificador. Importação de modelos e análise avulsa recebem rótulos visíveis.

Alinhamentos, geometrias, revisões manuais e formatos persistidos preservados. Sem salvamento ou aprovação automática e sem recuperação automática de rascunhos após queda do navegador. Radiometria e delta T revisável não fazem parte desta versão; SAM2 permanece desativado por padrão.

Validação: 161 testes Python, 12 suítes JavaScript e 82 testes de domínio nos módulos compilados; conferência em navegador com dados fictícios. Seis manuais e Ajuda sincronizados, com 181 páginas renderizadas e verificadas. Atualização e recuperação integral 0.34.4 → 0.34.5 → 0.34.4 aprovadas nas duas edições. Instaladores completos compilados e mantidos localmente.

Incrementais assinados para as 61 versões de origem já atendidas, agora incluindo a 0.34.4. Assinaturas, inventários e conteúdo dos ZIPs conferidos. O atualizador permanece inalterado; não foi repetida a matriz integral de recuperação das bases históricas.

Atualize pela ferramenta da própria edição, após salvar o trabalho e preparar o backup operacional. Não troque de edição durante a atualização.

## 0.34.4 — 03/12/2026

Corrigida a inclusão e substituição de JPGs de drone na galeria de Informações dos documentos, incluindo arquivos JPG/MPO. A cópia documental usa a imagem principal e mantém os originais intactos.

- Mantidos até três fotos, 10 MB por arquivo e 25 megapixels.
- Erros identificam a foto recusada e o motivo; nenhuma inclusão parcial do lote.
- Textos, legendas, alinhamentos, geometrias e revisões manuais preservados.
- Relatórios, laudos e intercâmbio mantêm as fotos documentais normalizadas.

Validação direcionada: 119 testes nos fontes e módulos compilados, dez suítes JavaScript e dez layouts no Edge. Fotos DJI 640 × 512, 1280 × 1024 e RGB 4032 × 3024 conferidas. Ajuda e seis manuais sincronizados, com 181 páginas renderizadas. Atualização e recuperação integral desde 0.34.3 nas duas edições; assinatura e integridade de todos os incrementais verificadas. Instaladores completos compilados e mantidos localmente.

## 0.34.3 — 03/12/2026

Cadastro da inspeção integrado ao novo visual, com todas as informações e validações preservadas. Galeria documental de até três fotos em Informações dos documentos, com prévia, substituição, remoção, legendas e ordenação.

- Cada ação salva somente a galeria, preservando textos em edição.
- Fotos e legendas aparecem no relatório e no laudo, na ordem definida.
- A foto anterior permanece como a primeira; exportação/importação conserva a galeria. Atualize o destino para 0.34.3 ou posterior.
- Alterações exigem nova conferência documental; documentos emitidos permanecem no histórico.
- Alinhamentos, geometrias, revisões manuais e funções existentes preservados.

Validação direcionada: 122 testes nos fontes e módulos compilados, dez suítes JavaScript e dez layouts no Edge. Ajuda e seis manuais sincronizados; 181 páginas renderizadas e conferidas. Atualização/recuperação integral desde a 0.34.2 nas duas edições. Incrementais assinados e verificados; instaladores completos mantidos localmente.

## 0.34.2 — 03/12/2026

Selecione a inspeção clicando na linha para ver seu resumo. O botão Resumo foi removido da lista; a aba Resumo dentro da inspeção permanece.

- Linha selecionada destacada, com acesso por Tab e Enter/Espaço.
- Abrir inspeção e Excluir inspeção mantêm suas ações independentes.
- Busca e ordenação preservam a correspondência do resumo; respostas atrasadas não substituem a seleção atual.
- Nenhuma gravação em cadastros, alinhamentos ou revisões ao selecionar uma linha.

Validação direcionada: 109 testes nos fontes e módulos compilados, dez suítes JavaScript e 12 cenários de interface no Edge. Manuais/Ajuda sincronizados, seis PDFs com 179 páginas conferidas. Atualização e recuperação integral desde a 0.34.1 nas duas edições. Pacotes incrementais assinados e verificados; instaladores completos mantidos localmente.


## 0.34.1 — 03/12/2026

Correções do novo design na revisão e em Fotos da inspeção:

- Sobreposição térmica com controle proporcional de 0 a 100%, usando o alinhamento salvo.
- Revisão do par adapta título, indicadores e ações à largura de Espaço das imagens (45–75%).
- Pointer, BBox, Máscara e Traçado são filtros independentes de exibição, com Máscara como padrão. A caixa Exibir duplicada foi removida.
- Nova ocorrência abre o editor somente por ação explícita; filtros e troca de imagem preservam os preenchimentos e não criam registros.
- Barra de seleção e ações em lote das fotos permanece no topo durante a rolagem da lista.
- Botões de salvar, reabrir e rejeitar usam a largura disponível, sem reduzir a fonte; em painéis estreitos, a quebra é organizada.

Regressão direcionada: 175 testes de fontes e módulos compilados, testes JavaScript pertinentes e conferência no Edge de 36 combinações de layout e 16 combinações dos filtros. Alinhamentos, geometrias e revisões humanas preservados nos cenários testados. Manuais e Ajuda sincronizados; seis PDFs (179 páginas) conferidos. Atualização e recuperação integral desde 0.34.0 nas duas edições. Assinaturas e integridade dos pacotes verificadas. Atualizador inalterado; matriz histórica integral não repetida.

Testes com dados sintéticos, sem chamadas pagas de IA ou alteração de instalações operacionais. Radiometria e delta T permanecem planejados separadamente.

## 0.34.0 — 03/12/2026

Novo design integrado aos fluxos reais de inspeção, revisão e documentação. Menu lateral compacto e retrátil, rolagem interna, Máscaras como exibição inicial, zoom até 700% e editor de ocorrências no mesmo espaço. Cadastro e edição completos, filtro de todas as classificações e contagens do relatório preservados.

Sobreposição da imagem térmica e projeção da ocorrência são ações distintas. A nova figura adicional RGB + térmica transparente é opcional no relatório; exige alinhamento salvo e atual e projeção conferida/aprovada. Não substitui as fotos ou os contornos. Laudo permanece independente. Alinhamentos, geometrias humanas, decisões e histórico preservados; abrir o painel não recalcula o alinhamento.

Regressão: 877 testes e 10 subtestes tanto nos fontes quanto nos módulos compilados; dez suítes JavaScript; inventário funcional comparado à 0.32.7. Fluxos de cadastro, revisão, projeção, relatório e laudo exercitados com dados sintéticos. APIs de IA simuladas, sem consumo de créditos. Manuais e Ajuda sincronizados; seis PDFs e 179 páginas conferidas. Atualização/recuperação integral 0.33.0 → 0.34.0 → 0.33.0 nas duas edições; assinatura e integridade dos 56 incrementais por edição verificadas. Matriz histórica sem repetição integral, pois o atualizador não mudou.

Radiometria, ΔT revisável e Contornos Térmicos Assistidos permanecem planejados. A transparência é uma figura qualitativa, sem medição de temperatura pelas cores.

## 0.33.0 — 01/12/2026

Novo espaço de trabalho: Visão geral com indicadores reais, Inspeções com painel Resumo e menu lateral retrátil. Sem ícone de conta; seção IA na Standard. Temas claro/escuro e funcionalidades de cada edição preservados, incluindo alinhamentos, sobreposição e revisões manuais. Manuais e Ajuda sincronizados. 859 testes e 10 subtestes nos fontes e módulos compilados; nove suítes JavaScript. Atualização e recuperação integral desde 0.32.7 nas duas edições; assinaturas e integridade de 55 incrementais por edição conferidas. Radiometria e delta T revisável permanecem planejados.

## 0.32.7 — 30/11/2026

Traçados contínuos e segmentação térmica adaptativa nas novas análises Standard; alinhamento estrutural complementar nas duas edições, preservando critérios de qualidade, geometrias humanas e aprovação técnica. Em 13 pares reais, alinhamentos aceitos passaram de 5 para 6; ajuste manual continua necessário nos demais. A amostra RGB ainda não demonstra ganho geral de precisão. Temas claro/escuro, manuais e Ajuda conferidos. Atualização e recuperação integrais desde 0.32.6 e integridade/assinaturas dos incrementais verificadas.

## 0.32.6 — 29/11/2026

Padronização semântica de botões e fluxo de sugestões da IA; lupa livre nos editores; seleção filtrada e ações em lote nas fotos, com confirmação, progresso e proteção contra alterações concorrentes. Reprocessamento sem duplicar pares na edição Standard. Temas claro/escuro, manuais e Ajuda sincronizados. Atualização e recuperação integrais desde 0.32.5 nas duas edições; incrementais assinados e integridade conferida.

## 0.32.5 — 28/11/2026

Etiquetas T1/T2/T3 com títulos laterais e seleção da projeção correspondente; aprovação em lote acima da decisão individual, cores e mensagens distintas; seletor de pares alinhado com distinção de nomes repetidos. A lista de inspeções esclarece fotos de referência. Validado nos temas claro e escuro, com preservação da geometria e revisão técnica. Manuais e Ajuda integral sincronizados. Atualização e recuperação desde 0.32.4 nas duas edições, incrementais assinados e integridade conferida. Algoritmo de alinhamento e modelos de detecção inalterados.

## 0.32.4 — 2026-11-28

- Alternativa de alinhamento por contornos estruturais com hipótese de escala EXIF, controle de ambiguidade e correspondências reservadas. Não substitui calibração ou aprovação técnica.
- Mensagens específicas para alinhamento insuficiente e máscaras fora da área verificada; ações de recarregar/tentar alinhamento separadas e contagem de referências manuais.
- 12 pares reais retestados: 4 alinhamentos aceitos; 3 das 19 máscaras disponíveis em sete pares projetáveis automaticamente. Os demais casos mantêm alternativa manual. Conjunto de desenvolvimento, sem alegação de validação independente.
- 827 testes e 10 subtestes em fontes/módulos compilados; temas claro/escuro, manuais/Ajuda e atualização/recuperação completas desde 0.32.3 nas duas edições. Incrementais assinados e verificados; modelos e atualizador inalterados.


## 0.32.3 — 2026-11-28

- Projeção térmica no painel lateral da revisão, com imagens estáveis e sem outra aba. Links antigos redirecionam ao novo fluxo.
- Tentativa automática quando elegível; referências e ajuste manual na própria revisão, aprovação explícita, responsável e histórico preservados.
- Proteção dos ajustes não salvos e contra edições concorrentes; retorno ao formulário de ocorrências com o rascunho preservado.
- Temas claro/escuro, seis manuais e Ajuda integral conferidos. 821 testes e 10 subtestes com fontes e módulos nativos; atualização/recuperação completas desde 0.32.2 nas duas edições. Todos os incrementais assinados e verificados.
- Limites do alinhamento automático e avaliação quantitativa YOLO pendente mantidos. Modelos/datasets e atualizador não alterados.


## 0.32.2 — 27/11/2026

- Título contextual ao lado do código, com ajuste nas bordas e quebra de títulos longos. Selecionar uma ocorrência não abre todos os títulos de suas marcações.
- Etiquetas próximas ao contorno, com ligação curta, fundo levemente transparente e cores preservadas. Destaque individual da marcação escolhida; teclado e clique/toque mantidos.
- Conferência nos temas claro e escuro, seleção, filtros e estabilidade das imagens. Cenas densas ou junto às bordas podem limitar o espaço disponível.
- Manuais comerciais e conteúdo integral da Ajuda atualizados em conjunto.

29 testes funcionais focados aprovados nos fontes e repetidos com os módulos compilados; nove casos JavaScript de posicionamento e regressão do progresso da revisão. Atualização e recuperação integrais desde a 0.32.1 nas duas edições. Assinatura, integridade e conteúdo dos 98 incrementais conferidos. Instaladores completos compilados localmente; entrega pública apenas de incrementais, manuais e integridade. Releases anteriores preservadas.

Revisão humana, geometrias e compatibilidade preservadas. Sem alteração de pesos ou datasets; avaliação quantitativa do YOLO ainda pendente e SAM2 desativado por padrão.

## 0.32.1 — 27/11/2026

- Nova ocorrência e Editar ocorrência têm ações alinhadas, ferramentas de ramificação separadas e avisos de salvamento junto aos botões.
- Dados da ocorrência abre o formulário; Salvar ocorrência, Salvar alterações e Salvar marcação distinguem cadastro, edição e complemento.
- Desfazer e Ctrl+Z fora dos campos recuperam a limpeza, remoção de ramificações e gestos geométricos. O histórico reinicia ao salvar ou trocar o segmento/destino.
- A lupa fica abaixo dos controles visíveis, inclusive ao mover, redimensionar e rolar. Conferência nos temas claro/escuro e janela estreita. Concluir e voltar à revisão permanece verde e não substitui salvar/aprovar.
- Manuais atualizados e conteúdo completo sincronizado no menu Ajuda.

79 testes funcionais focados aprovados nos fontes e repetidos com os módulos compilados; 37 casos de ponteiro/arraste e cenários de histórico/desfazer em JavaScript. Atualização e recuperação integrais desde a 0.32.0 nas duas edições. Assinatura, integridade e conteúdo dos 96 incrementais conferidos. Instaladores completos compilados localmente; entrega pública apenas de incrementais, manuais e integridade. Releases anteriores preservadas.

Revisão humana, geometrias e compatibilidade preservadas. Sem alteração de pesos ou datasets; avaliação quantitativa do YOLO ainda pendente e SAM2 desativado por padrão.

## 0.32.0 — 27/11/2026

### Revisão e geometria

- Etiquetas e regiões selecionam a ocorrência correspondente, com suporte a teclado e toque e imagens estáveis.
- Traçados abertos e ramificações podem ser desenhados e editados, preservando a geometria anterior. Não substituem máscaras de área no dataset.
- Na Standard, novas análises tentam localizar os alvos RGB em recortes e refinar sua geometria. Sem suporte local, a proposta anterior é preservada. A opção fica em Processamento; recortes adicionais consomem chamadas de IA.
- A projeção térmica tenta alinhamento automático com verificação de correspondências. Quando insuficiente, mantém a alternativa por referências manuais. Projeções continuam exigindo conferência e aprovação.

### Organização e documentos

- Inspeções pode ser ordenada por empreendimento, cliente ou torre, nos dois sentidos e junto com os filtros.
- Relatórios mostram progresso e resultado na própria tela. Leituras da interface não causam o bloqueio de manutenção; gravações concorrentes continuam protegidas.
- Temas claro e escuro, manuais e conteúdo completo da Ajuda atualizados em conjunto.

Os recursos automáticos podem omitir trechos ou propor posições incorretas. Não implicam aprovação técnica, calibração entre câmeras ou medidas físicas. A avaliação independente do YOLO permanece pendente; não foram treinados ou ativados novos modelos.

Testes funcionais completos, testes de interface e conferência com três pares reais. Atualização e recuperação integrais desde a 0.31.0 em cada edição; assinatura e conteúdo de todos os incrementais conferidos. Instaladores completos compilados localmente. Esta release contém incrementais assinados, manuais e integridade.

## 0.31.0 — 25/11/2026

### Retorno à revisão padronizado

- Nova ocorrência, Editar ocorrência e Projeção térmica na RGB mantêm o botão verde com texto branco **Concluir e voltar à revisão**, antes e depois de salvar.
- A confirmação de saída com alterações não salvas e o bloqueio durante operações foram preservados. Retornar não salva nem aprova automaticamente.
- Temas claro e escuro conferidos; manuais e conteúdo da Ajuda atualizados em conjunto. Cabeçalho e geometrias preservados.

### Proteção parcial do código

- Regras de análise e núcleo documental compartilhado por relatório e laudo compilados com Cython, mantendo PyInstaller. Na Standard, inclui as regras próprias de inferência YOLO.
- Instaladores e incrementais derivados do mesmo build, com auditoria de extensões e ausência de cópias Python dos módulos protegidos. Schemas, rotas e apresentação permanecem compatíveis.
- A compilação dificulta engenharia reversa, mas não garante sigilo de prompts, strings ou pesos e não substitui o licenciamento.

Bateria funcional completa executada com os módulos compilados. Atualização e recuperação integrais desde a 0.30.10 em cada edição, incluindo entrada e retirada das extensões; assinaturas e conteúdo de todos os incrementais conferidos. Instaladores completos compilados localmente; esta release contém apenas incrementais, manuais e metadados de integridade.

A avaliação quantitativa do YOLO permanece pendente; modelos e datasets não foram alterados.

## 0.30.10 — 25/11/2026

## Revisão e edição de ocorrências

- Reavaliar descrição com IA também em Nova ocorrência e Editar ocorrência, usando campos e geometria do rascunho. Funciona com descrição vazia. Aplicar sugestão preenche o campo; Salvar marcação grava o resultado e sua proveniência. A edição Parceiro mantém suas permissões, sem análise de imagens por IA.
- Revisão do par compacta, estados por imagem, ação para resolver pendências e detalhes sobrepostos. Abrir os detalhes não desloca nem redimensiona as fotos.
- Retorno padronizado: Concluir e voltar à revisão em verde para etapa salva/concluída; Voltar à revisão neutro quando pendente. Nos editores, junto de Salvar; na projeção, abaixo de Não incluir esta projeção. Rascunhos continuam protegidos.
- Cores, foco e layout conferidos nos temas claro e escuro. Cabeçalho global de 122 px preservado.
- Três manuais atualizados em cada edição. Todo o conteúdo dos manuais está refletido no menu Ajuda da mesma versão.

Testes concentrados nas funcionalidades afetadas, com dados sintéticos e provedor de IA simulado, sem chamadas pagas. Atualização e recuperação integrais desde 0.30.9 em ambas as edições; assinatura e conteúdo de todos os pacotes incrementais verificados. Instaladores completos compilados localmente, sem executáveis anexados à release.

A avaliação quantitativa do YOLO continua pendente. Nenhum modelo ou dataset é alterado por esta entrega.


## 0.30.9 — 25/11/2026

## Navegação e revisão mais organizadas

- Botões de retorno, Foto anterior e Ver original com aparência consistente e legibilidade nos temas claro e escuro. Navegação entre fotos agrupada e indicação da posição na inspeção.
- Resumo, Fotos e revisão e Documentos como abas uniformes. Ação de projeção térmica alinhada aos controles e afastada da borda.
- Marcações e evidências em seção expansível, preservando as ações de geometria e dando acesso mais direto aos campos técnicos. Cabeçalho global de 122 px e logo preservados.
- Aprovar todas as projeções permite confirmar as pendentes válidas do par após conferência humana. Usa o revisor da inspeção, preserva decisões anteriores e bloqueia origem desatualizada, geometria inválida e edição concorrente.
- Menos leituras repetidas ao abrir inspeções e verificar projeções. Prévias das imagens proporcionais à tela, com invalidação por conteúdo; original, lupa e edição mantêm alta resolução.

Validação focada: 73 testes de revisão, navegação, projeções, contexto dos documentos, Ajuda e preparação do build, além de conferência visual em notebook/desktop nos dois temas. Medições sintéticas mostram redução do tempo de abertura de inspeções; não representam todos os cenários de uso.

Inclui três manuais atualizados. Atualização e recuperação integrais testadas somente de 0.30.8 para 0.30.9 e de volta à 0.30.8, em cada edição. Assinatura e conteúdo de todos os incrementais conferidos; sem repetir instalações completas de todas as bases históricas.

Instaladores completos compilados localmente, sem anexos executáveis nesta release. Dados, originais, geometrias e histórico preservados. Avaliação quantitativa do YOLO permanece pendente; nenhum modelo ou dataset é alterado por esta entrega.


## 0.30.8 — 24/11/2026

## Descrição completa com o contexto do revisor

- A reavaliação com IA recebe orientação para reunir a observação da imagem, a classificação informada pelo revisor e as ressalvas específicas em um texto completo, pronto para conferir e aplicar.
- Distingue classificação selecionada pelo revisor, classificação já aprovada e proposta automática ainda pendente. Considera a identificação humana sem inventar como ela foi confirmada.
- Detalhes como perda de material ou substrato exposto dependem das evidências disponíveis ou do relato do revisor. O contorno térmico não determina automaticamente a extensão física do defeito.
- A tela identifica a **Descrição completa a aplicar** e separa o comentário complementar da IA. Aplicar preenche o campo Descrição; o salvamento continua explícito. Texto idêntico, edições humanas, histórico e proteções contra sugestões desatualizadas são preservados.

Validação focada: 34 testes de descrição, revisão, Ajuda e preparação do build. Fluxo de aplicar/salvar/reabrir conferido no navegador em desktop escuro e notebook claro, com respostas de IA simuladas. A qualidade da redação de provedores reais não foi avaliada por chamadas pagas nesta validação.

Inclui os três manuais atualizados. Atualizações incrementais assinadas, com conteúdo e integridade verificados. Teste integral de atualização e recuperação somente 0.30.7 → 0.30.8 → 0.30.7 em cada edição; bases históricas verificadas por inventários publicados autenticados, sem repetir instalações completas.

Instaladores completos compilados localmente, sem anexos executáveis nesta release. Dados existentes, revisão humana, geometrias e histórico preservados. Os cinco itens da avaliação quantitativa do YOLO continuam pendentes; não há treinamento nem alteração de modelos/datasets.


## 0.30.7 — 24/11/2026

## Correção da reavaliação de descrição

- Quando a IA retorna o mesmo texto, a tela informa **Descrição atual mantida / Sem alteração no texto**, sem oferecer Aplicar ou indicar alteração pendente.
- Descrição e avaliação da classificação são identificadas separadamente. A avaliação não é anexada automaticamente à descrição.
- Quando há uma nova redação, Aplicar sugestão continua preenchendo o campo para conferência e salvamento humanos. Fechar avaliação conserva o texto e devolve o foco ao botão de reavaliação.

Validação focada: 25 testes de descrição, revisão, Ajuda e preparação do build. Conferência do fluxo no navegador em desktop escuro e notebook claro, incluindo falha de gravação, nova tentativa e salvamentos seguintes. Não repetida a bateria de funcionalidades sem alterações.

Inclui os três manuais atualizados. Atualizações incrementais assinadas, com conteúdo e integridade verificados. Teste integral de atualização e recuperação somente 0.30.6 → 0.30.7 → 0.30.6 em cada edição; bases históricas verificadas por inventários publicados autenticados, sem repetir instalações completas.

Instaladores completos compilados localmente, sem anexos executáveis nesta release. Dados existentes, revisão humana, geometrias e histórico preservados. Os cinco itens da avaliação quantitativa do YOLO continuam pendentes; não há treinamento nem alteração de modelos/datasets.


## 0.30.6 — 24/11/2026

- Corrige o erro “A sugestão pertence a outra revisão/classificação” ao salvar novamente após aplicar e salvar uma descrição sugerida pela IA.
- Aplicar sugestão preenche e destaca o campo Descrição. O botão passa a Sugestão aplicada, sem indicar processamento contínuo; a gravação continua dependendo de Salvar alterações ou Salvar e aprovar.
- Após salvar, a proposta é encerrada corretamente. Falhas de gravação preservam texto e sugestão para nova tentativa. Histórico, revisão humana e geometrias permanecem preservados.

Inclui os manuais de instalação, configuração white label e uso atualizados.

Validação focada: 25 testes de descrição, revisão, ajuda e preparação do build; fluxo de aplicar/salvar novamente no navegador e indicadores JavaScript. Teste integral de atualização e recuperação somente 0.30.5 → 0.30.6 → 0.30.5 em cada edição. Pacotes de todas as bases suportadas com assinatura e conteúdo verificados; inventários históricos autenticados pelos manifestos assinados da publicação anterior.

Instaladores completos compilados localmente, sem anexos executáveis nesta release. A configuração e avaliação quantitativa do YOLO continuam pendentes; não houve treinamento ou alteração de modelos/datasets.


## 0.30.5 — 2026-11-24

- Revisão: Salvar e aprovar reúne a gravação dos campos e a decisão técnica. Ocorrências já validadas exibem Salvar alterações; Reabrir revisão retorna a Pendente. Histórico e conferência das marcações preservados.
- Biblioteca técnica: importação de TXT/Markdown longos em partes, sem perda de conteúdo. Títulos como ## Página 222 identificam a numeração impressa para conferência.
- Excluir material retira o documento das novas consultas, preservando original e versões históricas das referências utilizadas.
- Reavaliação da descrição com IA: o formato de resposta só permite as referências fornecidas pela Biblioteca técnica; sem fontes, a resposta não solicita citações. Aplicação e salvamento continuam humanos.

Inclui os manuais de instalação, configuração white label e uso atualizados.
Atualizações incrementais assinadas. Teste integral de atualização e recuperação: 0.30.4 → 0.30.5 → 0.30.4 em cada edição; demais pacotes com assinatura e integridade verificadas. Instaladores completos compilados localmente, sem anexos executáveis nesta release.

A avaliação quantitativa do YOLO permanece pendente: conferir pesos e classes; conjunto independente revisado; métricas por classe, máscaras, tempo e memória; comparação imagem inteira/recortes em RGB e térmica; ajustes ou novos treinos antes de ativar. Esta versão não conclui essa configuração nem treina ou ativa modelos automaticamente.

## 0.30.4 — 24/11/2026

- CPF/CNPJ reconhecidos automaticamente, com máscara e validação ao completar o preenchimento ou sair do campo. Não é mais necessário selecionar o tipo de documento.
- Fotografias mantêm tamanho e posição ao editar, salvar ou aprovar ocorrências. Campos técnicos e navegação ficam mais compactos em telas estreitas.
- Biblioteca técnica opcional em Configurações: importação de PDF/TXT/MD, conferência, ativação explícita e referências com fonte, edição, página e trecho. Sem biblioteca ativa, o funcionamento habitual é mantido.
- Inicializador reorganizado, com estados de OpenAI e Claude em linhas separadas e ações alinhadas.
- Ajuda e manuais de instalação, configuração white label e uso atualizados.
- Reavaliar descrição com IA para qualquer classificação: comparar a sugestão, aplicar ou manter o texto atual. A consulta é explícita; a revisão humana continua necessária para salvar/aprovar.
- Biblioteca consultada na análise, reavaliação e preparação da minuta. Digitalizações permitem transcrição manual ou OCR de uma página por solicitação explícita de IA.
- YOLO pode apresentar candidatos próprios como sugestões pendentes, com origem, conflitos e métricas de contribuição visíveis. Não há treino/ativação automática nem afirmação de ganho de acurácia; a avaliação quantitativa com conjunto independente permanece pendente.
- Atualização/recuperação integral a partir da 0.30.3 em ambas as edições.

## 0.30.3 — 24/11/2026

- Transferências concluídas deixam de manter o painel aberto. Histórico e downloads acessíveis pelo botão Transferências, sem duplicar o progresso na tela da operação.
- Listas de seleção em ordem alfabética pelo texto em português, preservando valores selecionados e códigos internos.
- Ocorrências com códigos curtos consistentes na revisão, edição, marcações, projeções e novos documentos, inclusive em registros antigos/importados.
- Removido Configurar IA do inicializador. As chaves são gerenciadas em Configurações > Inteligência artificial; o inicializador informa separadamente o cadastro de OpenAI e Claude.
- Ajuda e três manuais atualizados por edição.
- No Standard, reprocessamento substitui o conjunto ativo com preservação da versão anterior no histórico; falhas preservam os dados anteriores e pares são salvos juntos. Novos achados exigem revisão.
- Atualização/recuperação integral a partir da 0.30.2 nas duas edições; incrementais assinados e manuais conferidos.

## 0.30.2 — 23/11/2026

- Importação e exportação com progresso por etapa, histórico recolhível e identificação da inspeção. Ocultar o aviso mantém o pacote disponível para download; a remoção do arquivo é separada.
- Corrigidos pacotes consecutivos, retorno à tela, resultados antigos e bloqueio de fechamento durante transferências.
- CPF/CNPJ validados ao completar ou sair do campo, com mensagens junto ao preenchimento. Seletor CPF/CNPJ no cliente; documentos antigos inalterados preservados.
- Sistemas construtivos com seleção múltipla e orientações específicas para novas análises. Inspeções anteriores conservam a orientação até adoção explícita; filas em andamento, revisões e geometrias humanas preservadas.
- Corrigidos os links Criar chave de OpenAI e Claude. Ajuda e manuais atualizados.
- Atualização/recuperação integral verificada somente a partir da 0.30.1 nas duas edições; incrementais assinados com integridade conferida e seis manuais incluídos.

## 0.30.1 — 24/11/2026

- Correção de interface: o item Profissionais responsáveis do menu lateral de Configurações não quebra mais em duas linhas.
- Atualização/recuperação integral verificada a partir da 0.30.0 nas duas edições; incrementais assinados com integridade conferida. Manuais da versão incluídos.

## 0.30.0 — 23/11/2026

- Importação e exportação de inspeções em segundo plano, com barra de progresso e painel visível em qualquer tela.
- CPF e CNPJ com máscara e validação, incluindo o CNPJ alfanumérico; cadastros existentes preservados.
- Menu Ajuda com o conteúdo dos manuais e perguntas frequentes; correções de interface em janelas estreitas, contraste e Profissionais responsáveis.
- Análise avulsa sem travar a tela; exportação Detect não trata Indeterminado aprovado como fundo; escritas de outro site recusadas.
- Atualização/recuperação integral verificada a partir da 0.29.1 nas duas edições; incrementais assinados com integridade conferida. Manuais da versão incluídos.

## 0.29.1 — 23/11/2026

- Análises com Claude (Anthropic) passam a solicitar o contorno de cada ocorrência, como já ocorria com a OpenAI; antes, a revisão podia exibir apenas o retângulo automático da BBox.
- Requisições à OpenAI, prompts e dados existentes inalterados. Revisões humanas e geometrias preservadas.
- Atualização/recuperação integral verificada a partir da 0.29.0 na edição Standard; incrementais assinados com integridade conferida nas duas edições. Manuais da versão incluídos.

## 0.29.0 — 23/11/2026

- Provedor de IA configurável: OpenAI (padrão, GPT-5.6) ou Claude, da Anthropic (Claude Opus 5.5 ou Sonnet 5.5), escolhido separadamente para a análise de imagens (Standard) e para a redação do laudo (Standard e Parceiro).
- Nova seção Configurações > Inteligência artificial, também aberta pelo botão Configurar IA da janela do aplicativo: cadastrar, trocar, remover e testar chaves; modelo por tarefa; detalhe da imagem e segundas passadas com estimativa de chamadas. A troca de chave vale sem reiniciar.
- Chaves continuam criptografadas pelo Windows, não voltam ao navegador e não entram em backups nem em pacotes de intercâmbio. A chave OpenAI já cadastrada continua válida. Chaves Claude devem ser criadas dentro de um workspace do Claude Console.
- Cada análise e minuta registra o provedor e o modelo utilizados. Revisões humanas, geometrias, relatórios e dados existentes preservados.
- Atualização/recuperação integral verificada a partir da 0.28.32 em cada edição; incrementais assinados com integridade conferida e seis manuais atualizados.

## 0.28.32 — 22/11/2026

- Standard: fluxo unificado de criação, validação e configuração do treinamento RGB/térmico; dataset e tarefa preservados na passagem ao treino.
- Inspeções de teste podem ser excluídas dos próximos datasets sem apagar fotos ou revisões. Cópias idênticas são consolidadas quando as anotações coincidem; divergências ficam fora e são informadas para revisão.
- Botões e campos rotulados, busca de inspeções, estado de seleção, opções avançadas recolhidas e preset de teste curto.
- Revisões humanas, geometrias, relatórios e dados existentes preservados. Parceiro continua sem treinamento YOLO local.
- Atualização/recuperação integral verificada a partir da 0.28.31 em cada edição; incrementais assinados com integridade conferida e seis manuais atualizados.

## 0.28.31 — 22/11/2026

- Corrige os botões de confirmação e salvamento ao trocar entre regiões na projeção térmica na RGB.
- Coordenadas percentuais fracionárias válidas passam a ser aceitas sem arredondar a geometria; valores vazios ou fora de 0–100% continuam bloqueados.
- Atualiza o estado dos controles após salvar e ao terminar de arrastar um vértice.
- Manuais atualizados. Atualizador inalterado; teste integral de atualização e recuperação a partir da 0.28.30 em Standard e Parceiro.

## 0.28.30 — 22/11/2026

Projeções térmicas visíveis na revisão RGB, com camada e estados próprios; responsável obtido da inspeção sem campo repetido; editor reutilizado com retorno sem duplicação de abas; organização de imagens, ferramentas e decisões; lupa legível e redimensionável nos temas claro e escuro.

Sessenta incrementais assinados (30 bases por edição). Teste integral somente 0.28.29 → 0.28.30 → 0.28.29 em Standard e Parceiro; assinatura e integridade conferidas em todos os pacotes. Três manuais por edição. Instaladores completos distribuídos separadamente.

## 0.28.29 — 21/11/2026

- Projeção de máscaras térmicas revisadas sobre a RGB nas edições Standard e Parceiro, com alinhamento por referências do par e sem nova localização pela IA.
- Ajuste manual, identificação do revisor e aprovação explícita antes da inclusão em documentos. Origem térmica identificada; invalidação quando a origem muda. Originais, revisões e datasets preservados.
- Instaladores completos compilados localmente. Distribuição pública somente de incrementais assinados, manuais e metadados de integridade.
- Teste integral de atualização/recuperação somente a partir da 0.28.28 nas duas edições; assinatura e integridade de todos os pacotes verificadas. SAM2 continua desativado por padrão.

## 0.28.28 — publicada em 21/11/2026

- **Separar em nova ocorrência:** em Editar ocorrência, escolha uma marcação de uma ocorrência com dois ou mais segmentos. O segmento passa a ter código, classificação e informações próprios. Geometria e histórico são preservados; origem e destino voltam para revisão. Cancelamento não grava e conflitos entre janelas impedem sobrescrita.
- **Formulários padronizados:** Elemento, Sistemas envolvidos, Localização, Incerteza ou limitação, Classificação da ocorrência, Descrição e Observações/Justificativa. Classificações em ordem alfabética, mantendo códigos internos e registros anteriores.
- Inclusão e edição da incerteza/limitação, inclusive sua remoção. Alterar classificação ou limitação mantém a exigência de justificativa; elemento, sistema e localização continuam dispensados.
- **Lupa à direita, abaixo do cabeçalho**, respeitando o cabeçalho próprio das janelas de marcação. Barra de ferramentas da revisão com alturas e espaçamentos alinhados e quebra organizada.
- **Standard: dataset e modelo térmico independentes.** Exportação de caixas ou máscaras revisadas de imagens _T, separada da RGB _V; manifesto por modalidade e verificações de revisão, máscaras, divisão por inspeção e duplicatas.
- Seleção da modalidade e do dataset compatível no treinamento. Importação, registro de candidatos e ativação térmica separados do modelo RGB; treinamento não ativa automaticamente o resultado. É possível desativar a assistência térmica.
- O modelo térmico ativo refina marcações multimodais compatíveis na própria térmica, em pares ou arquivos _T isolados. Sem modelo térmico ativo, continua a análise multimodal. Não transfere coordenadas RGB, não mede temperatura pelas cores e preserva geometrias humanas. Parâmetros numéricos e dispositivo são compartilhados; os pesos são selecionados por modalidade.

## Validação e distribuição

- Testes dirigidos de revisão/edição, dataset, inferência, filas retomáveis, restrições da edição Parceiro, relatórios e laudos aprovados; interface conferida em notebook/desktop e temas claro/escuro. Dados fictícios; nenhuma chamada paga de IA.
- Standard: treinamento térmico real de uma época e inferência CUDA com dados fictícios aprovados. Esse teste valida o funcionamento do fluxo, não a qualidade diagnóstica. Nenhum modelo treinado com dados de clientes acompanha a distribuição; avalie seus candidatos antes de ativá-los.
- Instaladores completos Standard e Parceiro compilados e mantidos somente localmente. Fontes incorporadas, abertura dos executáveis e PDFs dos manuais conferidos.
- Teste integral de atualização e recuperação somente **0.28.27 → 0.28.28 → 0.28.27** nas duas edições. Atualizador inalterado.
- Seis manuais revisados: 128 páginas; 116 equivalentes à versão anterior fora do número da versão. Capas e páginas modificadas conferidas visualmente; PDFs incorporados conferidos por pixels.
- Assinatura e integridade verificadas para 28 bases por edição: 0.27.0 a 0.27.3 e 0.28.4 a 0.28.27. Cada release contém 60 anexos: 28 incrementais, 28 manifestos assinados, três manuais e lista SHA-256.
- Releases e bundles anteriores preservados. Sem nova configuração manual ou alteração do portal de licenças. Revisão humana e compatibilidade preservadas; SAM2 permanece desativado por padrão. A edição Parceiro mantém seu escopo sem treinamento/inferência local.

## 0.28.27 — publicada em 20/11/2026

- **Filtro exclusivo do relatório por classificação:** seção expansível com todas as categorias, quantidades revisadas e seleção múltipla. Permite emitir, por exemplo, somente Destacamento e Desplacamento.
- PDF, totais, marcações das fotos e galeria respeitam a classificação final da revisão. Pares elegíveis acompanham como referência; classificações excluídas não recebem marcações. Seleção sem achados elegíveis é recusada. Alterar o filtro exige nova prévia. O laudo e as análises originais permanecem independentes.
- Catálogo central para nomes, opções de classificação, vocabulário da IA, cores e considerações técnicas. Códigos legados e índices existentes dos modelos YOLO preservados; cadastrar uma categoria não treina automaticamente um modelo.
- **Revisão do par acima das imagens**, com detalhes expansíveis e navegação de ocorrências na coluna direita.
- Etapas da inspeção com cores de conclusão/etapa atual; logo proporcional uniforme, mantendo cabeçalho de 122 px e logo de 64 px até 260 px de largura.
- Botões de ocorrência uniformes em duas colunas no painel estreito; espaçamento corrigido entre o pacote de importação e Conferir pacote.

## Validação e distribuição

- Testes dirigidos de classificação, relatórios/galeria, proteção da prévia, laudos, importação, dataset/YOLO e revisão aprovados. Interface conferida em notebook e desktop, temas claro/escuro, com dados fictícios e sem chamadas pagas de IA.
- Instaladores completos Standard e Parceiro compilados e mantidos somente localmente; fontes incorporadas e abertura dos executáveis conferidas.
- Teste integral de atualização e recuperação somente **0.28.26 → 0.28.27 → 0.28.26** nas duas edições. Atualizador inalterado.
- Seis manuais atualizados: capas e páginas modificadas revisadas visualmente; 123 das 125 páginas equivalentes à versão anterior fora do número da versão. PDFs incorporados conferidos por pixels.
- Assinatura e integridade dos incrementais para 27 bases por edição: 0.27.0 a 0.27.3 e 0.28.4 a 0.28.26. Cada release contém 58 anexos: 27 incrementais, 27 manifestos assinados, três manuais e lista SHA-256.
- Releases e bundles anteriores preservados. Não há nova configuração manual ou atualização do portal de licenças. Revisão humana e geometrias preservadas; SAM2 permanece desativado por padrão.

## 0.28.26 — publicada em 20/11/2026

- Cabeçalho global com **122 px de altura** nas telas principais.
- Logo com **64 px de altura** e largura adaptável, limitada a **260 px**, preservando suas proporções.
- Logo, subtítulo e navegação alinhados; a disposição compacta permanece dentro dos mesmos 122 px.

## Validação e distribuição

- Validação funcional simplificada conforme solicitado: conferência visual e das medidas em 1366 × 768 e 1024 × 768, além da revisão do diff. Baterias amplas de funcionalidades não foram repetidas para esta alteração visual.
- Compilações Standard e Parceiro verificadas, com conferência das fontes incorporadas e abertura dos executáveis.
- Teste integral de atualização e recuperação somente **0.28.25 → 0.28.26 → 0.28.25** nas duas edições. Atualizador inalterado.
- Seis manuais com a versão atualizada: capas conferidas visualmente e 125 páginas comparadas com a edição anterior, excluindo apenas a grafia do número da versão. PDFs incorporados aos instaladores conferidos por pixels.
- Assinatura e integridade conferidas para 26 bases por edição: 0.27.0 a 0.27.3 e 0.28.4 a 0.28.25. Cada release contém 56 anexos: 26 incrementais, 26 manifestos assinados, três manuais e lista SHA-256.
- Instaladores completos mantidos somente localmente. Releases e bundles anteriores preservados. Não há configuração manual nova nem alteração no portal de licenças, dados, revisão humana, geometrias ou relatórios. SAM2 permanece desativado por padrão.

## 0.28.25 — publicada em 20/11/2026

- **Cabeçalho uniforme:** logo, subtítulo, menu e versão mantêm tamanho e posição nas telas principais. A barra de rolagem deixa de deslocar o cabeçalho; janelas menores usam o mesmo padrão de duas linhas. O modo ampliado da revisão mantém seu comportamento de ocultação explícita.
- **Navegação com contexto:** Inspeções permanece destacada na revisão vinculada e na importação; Análise avulsa identifica a revisão independente. Configurações possui título e navegação local consistentes, com indicação acessível da seção ativa.
- **Ações mais diretas:** Excluir inspeção fica ao lado de Abrir inspeção, com menor destaque visual e confirmação preservada. Ações da foto reúne reprocessar e excluir na Standard; a Parceiro apresenta exclusão direta, sem menu de um único item.
- **Manuais atualizados:** instalação, uso e configuração white label acompanham os novos caminhos da interface.

## Após atualizar

- Não há configuração manual nova nem atualização do portal de licenças. Dados, originais, geometrias, revisão humana, lupa, editores de ponto/caixa/máscara e documentos históricos são preservados. SAM2 continua desativado por padrão.

## Validação e distribuição

- 40 testes Python pertinentes aprovados: contexto de navegação nas duas edições, exclusão, aparência, marca e layout da revisão. Sem chamadas pagas de IA ou uso de dados reais.
- Conferência visual com dados fictícios: oito rotas em notebook 1366 × 768 e desktop 1920 × 1080, temas claro/escuro e janela compacta 1024 × 768. Cabeçalho e navegação com medidas iguais entre telas; filtros e menus conferidos. Não constitui auditoria completa com leitores de tela.
- Seis manuais comerciais, 125 páginas, revisados visualmente; PDFs incorporados aos instaladores conferidos por comparação de pixels.
- Teste integral somente **0.28.24 → 0.28.25 → 0.28.24** nas duas edições: aplicação, abertura, recuperação, integridade restaurada e preservação de arquivos não gerenciados. Atualizador inalterado; matriz integral histórica não repetida.
- Assinatura e integridade verificadas para 25 bases por edição: 0.27.0 a 0.27.3 e 0.28.4 a 0.28.24. Cada release contém 54 anexos: 25 incrementais, 25 manifestos assinados, três manuais e lista SHA-256.
- Instaladores completos compilados e mantidos somente localmente. Releases e bundles anteriores preservados.

## 0.28.24 — publicada em 20/11/2026

- **Mais espaço para as imagens:** cabeçalho compacto, informações auxiliares recolhidas e fotografias ajustadas à área disponível. O modo ampliado preserva os atalhos para a inspeção e para Fotos e Revisão.
- **Par estável:** RGB sempre à esquerda e térmica à direita, mesmo ao trocar a imagem ativa. Cabeçalhos alinhados e indicação explícita de qual imagem recebe a marcação.
- **Navegação persistente:** identificação, filtro e botões anterior/próxima permanecem visíveis acima do painel de ocorrências. A navegação leva ao início do cartão; botões sem destino ficam desabilitados.
- **Pendências consistentes:** o filtro Com qualquer pendência reúne decisões, campos técnicos incompletos e máscaras desatualizadas, usando os mesmos dados salvos dos indicadores. Aguardando decisão é um filtro separado. A confirmação de fotos sem ocorrências continua acessível pelo cartão e pelos indicadores.
- **Legibilidade e acessibilidade:** textos auxiliares maiores, modos de visualização com estado selecionado exposto às tecnologias assistivas e legendas das marcações dimensionadas para a tela. Claro, Escuro e Sistema preservados.

## Após atualizar

- Sem configuração manual nova ou atualização do portal de licenças. Filtrar e navegar não salvam campos nem aprovam ocorrências. Dados, originais, geometrias, revisão humana, lupa, editores de ponto/caixa/máscara e documentos históricos permanecem preservados. SAM2 continua desativado por padrão.
- O ajuste de legendas é exclusivo da visualização da revisão; mantém as dimensões da imagem e as coordenadas. A renderização padrão dos relatórios e entregas permanece preservada.

## Validação e distribuição

- 71 testes Python pertinentes aprovados, além de 35 casos de edição por ponteiro e verificações JavaScript dos indicadores. Sem chamadas pagas de IA ou uso de dados reais.
- Conferência da revisão com dados fictícios em notebook 1366 × 768 e desktop 1920 × 1080, nos temas claro e escuro: par, imagem ativa, filtros, navegação, campos não salvos, lupa, área ampliada e janelas de nova/edição de ocorrência.
- Seis manuais comerciais, 125 páginas, revisados visualmente; PDFs incorporados aos instaladores conferidos por comparação de pixels.
- Teste integral somente **0.28.23 → 0.28.24 → 0.28.23** nas duas edições, incluindo aplicação, abertura, recuperação, integridade restaurada e preservação de arquivos não gerenciados. Atualizador inalterado; matriz integral histórica não repetida.
- Assinatura e integridade verificadas para 24 bases por edição: 0.27.0 a 0.27.3 e 0.28.4 a 0.28.23. Cada release contém 52 anexos: 24 incrementais, 24 manifestos assinados, três manuais e lista SHA-256.
- Instaladores completos compilados e mantidos somente localmente. Releases e bundles anteriores preservados.

## 0.28.23 — publicada em 15/11/2026

- Cadastro e edição da inspeção organizados em identificação, profissionais e dados da inspeção. Campos opcionais **WhatsApp ou telefone do cliente** e **CPF/CNPJ**, com máscaras, validação de tamanho e preservação na exportação/importação. Telefones aceitam DDD com dez ou onze dígitos; CPF onze e CNPJ quatorze. Sem inclusão automática desses campos nos PDFs.
- Responsável pela inspeção e responsável pela revisão/relatório exibem somente o nome. Operador de drone exibe nome e ID SARPAS na própria seleção, sem repetição. Responsável técnico pelo laudo mantém os dados profissionais. **Informações complementares dos documentos** estão no **Resumo**, expandidas por padrão.
- Revisão com ferramentas e indicadores compactos, mais espaço para as imagens, motivos claros para pendências e acesso direto ao campo que precisa de preenchimento. Rótulos **Aprovar marcação** e **Aprovar ocorrência** distinguem as decisões. Ajustes de contraste nos temas Claro, Escuro e Sistema; navegação principal renomeada para **Análise avulsa**.
- Laudo organizado em cinco etapas: **Conferir dados → Preparar minuta → Revisar conteúdo → Conferir PDF → Emitir entrega**. Resumo das fotos incluídas e excluídas segue a regra efetiva do PDF. Estados de minuta salva, atualizada e desatualizada ficam explícitos; confirmações humanas e histórico continuam preservados.
- **Pausa por falta de créditos na preparação da minuta**, com etapas concluídas preservadas e botão **Retomar preparação**, inclusive após fechar e reabrir o aplicativo. Somente etapas compatíveis são reutilizadas; dados, revisão, instruções, modelo ou contexto diferentes exigem nova preparação. Uma chamada interrompida sem resultado válido precisa ser refeita. A minuta anterior só é substituída após sucesso integral.

## Após atualizar

- Não há configuração manual nova nem atualização necessária do portal de licenças. Cadastros antigos, originais, revisões humanas, geometrias e documentos históricos permanecem preservados. SAM2 continua desativado por padrão.
- Preparar e retomar a minuta consomem créditos nas chamadas necessárias. Salvar textos, conferir o PDF e emitir não fazem nova chamada à IA. A retomada é uma ação explícita depois de regularizar o saldo ou limite.

## Validação e distribuição

- Testes pertinentes de laudo, cadastro, contatos, portabilidade e revisão aprovados; bateria final de 24 testes Python, seis cenários JavaScript do laudo e verificações de indicadores e máscaras. Falta de créditos, reinício, retomada, entradas incompatíveis e concorrência simulados sem chamadas pagas.
- Interface conferida com dados fictícios em notebook, desktop e formulário estreito, nos três temas. Fluxo de pausa/reinício/retomada, salvamento, prévia e emissão conferido. O aceite do aplicativo instalado e dos links em leitores de PDF permanece com o responsável.
- Seis manuais comerciais, 123 páginas, atualizados e revisados visualmente; conteúdo incorporado aos instaladores conferido.
- Teste integral de atualização, abertura, recuperação e nova abertura somente **0.28.22 → 0.28.23 → 0.28.22**, nas duas edições. Atualizador inalterado; matriz integral histórica não repetida.
- Assinatura e integridade verificadas para 23 bases por edição: 0.27.0 a 0.27.3 e 0.28.4 a 0.28.22. Cada release contém 50 anexos: 23 incrementais, 23 manifestos assinados, três manuais e lista SHA-256.
- Instaladores completos compilados e mantidos somente localmente. Releases e bundles anteriores preservados.

## 0.28.22 — publicada em 15/11/2026

- Relatório, laudo e pacote de entrega utilizam a mesma seleção fotográfica: fotos com ocorrências aprovadas ou corrigidas e revisão concluída, acompanhadas da referência RGB/térmica quando aplicável. Fotos isoladas sem ocorrências e fotos com apenas ocorrências rejeitadas não entram no registro fotográfico. Os estados de revisão humana e referência do par continuam distintos.
- Uma única barra de progresso junto à ação acionada: preparar minuta, abrir prévia ou finalizar revisão e gerar entrega. Exibe etapas e contagens disponíveis; fica indeterminada quando não há total conhecido. Os controles são liberados novamente após conclusão ou erro.
- Menor retenção de imagens decodificadas durante a geração do PDF, com limpeza dos arquivos temporários. Na amostra sintética de 64 imagens 4K com marcações, o pico do processo isolado caiu de 541,2 MB para 182,2 MB; as 72 páginas permaneceram visualmente idênticas. Esse resultado não representa a memória total do aplicativo com YOLO nem estabelece requisitos mínimos de hardware.
- Mantidos o PDF otimizado e os links para imagens em alta resolução, já disponíveis na 0.28.21 também para o laudo. Ao incluir imagens com marcações, extraia todo o ZIP e preserve a pasta **imgs** e **Abrir_imagens.html**. Os links locais no PDF dependem do leitor; no navegador, use a galeria offline. O ZIP pode continuar grande pelas imagens em alta resolução.

## Após atualizar

- Se a seleção de fotos de uma minuta existente mudar, prepare uma nova minuta explicitamente e confira uma nova prévia. A geração com IA consome créditos; documentos e entregas históricos permanecem intactos.
- Não há configuração manual nova nem atualização necessária do portal de licenças. Originais, dados, revisões humanas e geometrias preservados. SAM2 permanece desativado por padrão.

## Validação e distribuição

- 98 testes Python pertinentes das correções aprovados; na preparação final da versão, oito testes focados e seis cenários JavaScript passaram. Sem chamadas pagas de IA nos testes.
- Seis manuais comerciais, 119 páginas, atualizados e revisados visualmente; os manuais incorporados aos instaladores foram conferidos.
- Testes integrais de atualização, abertura e recuperação: **0.28.21 → 0.28.22 → 0.28.21**, nas duas edições. Atualizador inalterado; matriz integral histórica não repetida.
- Assinatura e integridade verificadas para 22 bases por edição: 0.27.0 a 0.27.3 e 0.28.4 a 0.28.21. Cada release contém 48 anexos: 22 incrementais, 22 manifestos assinados, três manuais e lista SHA-256.
- Instaladores completos compilados e mantidos somente localmente. Releases e bundles anteriores preservados. Faça o backup operacional habitual antes de atualizar.
- Os fluxos de progresso passaram em testes automatizados de sucesso e falha; PDFs foram renderizados e comparados. O aceite interativo da tela instalada e da abertura dos links em leitores de PDF permanece com o responsável.

## 0.28.21 — publicada em 14/11/2026

- Indicadores de revisão na tela do par RGB/térmico, atualizados após salvar, com decisões pendentes, campos técnicos e acesso à pendência. Alterações não salvas, referência do par e revisão humana são estados distintos. Posição de navegação separada das contagens da inspeção.
- Revisão concluída — minuta desatualizada: campos atuais separados das pendências da minuta anterior. Orientação para preparar uma nova minuta, com geração por IA explícita e nova conferência. Bloqueios de emissão preservados.
- PDF otimizado; ao incluir marcações na entrega, imagens em alta resolução em imgs e galeria offline Abrir_imagens.html por Localização. Links relativos no PDF para leitores compatíveis; no navegador, usar a galeria. Extrair o pacote inteiro e manter sua estrutura. Originais preservados; ZIP pode continuar grande.
- Correção da seleção e arraste de vértices na criação de máscara, sem duplicar pontos. Ctrl + arraste preservado.
- 56 testes Python finais pertinentes, 35 casos de ponteiro e teste do JavaScript dos indicadores aprovados, sem chamadas pagas de IA. Seis manuais comerciais, 119 páginas, revisados visualmente. PDF fictício comparado: 2.074.966 → 680.211 bytes; redução varia conforme as imagens.
- Atualização, abertura e recuperação integrais somente 0.28.20 → 0.28.21 → 0.28.20 nas duas edições. Atualizador inalterado. Assinatura e integridade verificadas para 21 bases por edição (0.27.0 a 0.27.3 e 0.28.4 a 0.28.20). 46 anexos por release: 21 incrementais, 21 manifestos, três manuais e SHA-256.
- Conferência interativa da tela e dos links em leitores de PDF permanece pendente: a automação do navegador foi interrompida por não identificar a URL com segurança. Links, galeria e preservação de campos conferidos em testes automatizados; PDFs revisados visualmente.
- Sem configuração manual ou atualização do portal de licenças. Instaladores completos somente locais. Fazer backup operacional antes de atualizar; versões anteriores preservadas.

## 0.28.20 — publicada em 12/11/2026

- Standard: pausa do lote por falta de créditos ou bloqueio financeiro da API. Interrompe novos envios e preserva resultados das chamadas já iniciadas. Limites temporários recebem tentativas limitadas com espera.
- Fila, imagens e configurações persistem após fechar o aplicativo. Retomar processamento continua apenas as pendentes, sem refazer análises concluídas ou substituir revisões humanas. Pares RGB/térmicos preservados. Progresso separado por situação, acesso ao faturamento e descarte da fila pendente sem excluir resultados salvos.
- Recuperação disponível para lotes iniciados na 0.28.20; falhas antigas exigem selecionar novamente apenas fotos não concluídas. Filas ficam no computador de origem e não integram a exportação de inspeção. A 0.28.19 não retoma essas filas. Chamadas interrompidas antes de salvar a resposta podem precisar ser repetidas e gerar consumo.
- Parceiro sincronizado, preservando revisão, importação e documentos; análise de fotos permanece exclusiva da Standard. Sem ajuste manual de configuração ou atualização do portal de licenças.
- 114 testes pertinentes e retomada após reinício conferida na interface com dados fictícios, sem chamadas pagas de IA. Atualização, abertura e recuperação integrais somente 0.28.19 → 0.28.20 → 0.28.19 nas duas edições. Atualizador inalterado; matriz integral histórica não repetida.
- Vinte bases por edição, 0.27.0 a 0.27.3 e 0.28.4 a 0.28.19, com assinatura e integridade verificadas. Cada release contém 44 anexos: vinte incrementais, vinte manifestos, três manuais e lista SHA-256. Seis manuais revisados visualmente, 107 páginas.
- Instaladores completos somente locais. Faça backup operacional antes de atualizar. Bundles e releases anteriores preservados.

## 0.28.19 — publicada em 12/11/2026

- Ctrl + clique e arrastar permite mover a máscara inteira em Nova ocorrência e Editar ocorrência, preservando forma e tamanho dentro da imagem. Edição de vértices, lupa, salvamento explícito e revisão humana preservados.
- Destacamento passa a aparecer como **Desplacamento**; Descolamento aparente passa a aparecer como **Destacamento**. São categorias distintas, aplicadas automaticamente a registros existentes e novos, com os mesmos vínculos, modelos e histórico. Concreto desplacado permanece separado. Não é necessário executar script sobre as inspeções.
- Minutas afetadas precisam ser atualizadas e passar por nova prévia. Textos livres, documentos emitidos e instruções editoriais não são reescritos; confira as referências aos nomes anteriores. Sem ajuste manual de configuração ou atualização do portal de licenças.
- 174 testes e 10 subtestes, 22 casos de eventos de arraste e quatro verificações finais de classificação aprovados. Fluxo visual conferido com dados fictícios. Atualização, abertura e recuperação integrais somente 0.28.18 → 0.28.19 → 0.28.18 nas duas edições. Atualizador inalterado; matriz integral histórica não repetida.
- Dezenove bases por edição, 0.27.0 a 0.27.3 e 0.28.4 a 0.28.18, com assinatura e integridade verificadas. Cada release contém 42 anexos: dezenove incrementais, dezenove manifestos, três manuais e lista SHA-256. Seis manuais revisados visualmente, 106 páginas.
- Instaladores completos somente locais. Faça backup operacional antes de atualizar. Ao retornar à versão anterior, voltam os nomes e os controles daquela versão.

## 0.28.18 — publicada em 11/11/2026

- Corrigida a lupa da tela de revisão que abria sem mostrar a fotografia. Os temas preservam imagem ampliada, zoom e acompanhamento do cursor. Validação com RGB e térmica nos temas Claro, Escuro e Usar tema do sistema.
- Lupa de Nova ocorrência e Editar ocorrência, marcações humanas, revisões e documentos preservados. Sem ajuste manual de configuração ou atualização do portal de licenças.
- Quatro testes direcionados de aparência e preparação do build aprovados. Atualização, abertura e recuperação integrais somente 0.28.17 → 0.28.18 → 0.28.17 nas duas edições. Atualizador inalterado; matriz integral histórica não repetida.
- Dezoito bases por edição, 0.27.0 a 0.27.3 e 0.28.4 a 0.28.17, com assinatura e integridade verificadas. Cada release contém 40 anexos: dezoito incrementais, dezoito manifestos, três manuais e lista SHA-256. Seis manuais revisados visualmente, 104 páginas.
- Instaladores completos somente locais. Faça backup operacional antes de atualizar. Ao retornar à 0.28.17, a falha visual da lupa da revisão pode reaparecer.

## 0.28.17 — publicada em 11/11/2026

- Geração de laudos extensos em lotes automáticos, reunidos em uma única minuta. Escopos pequenos mantêm uma chamada. Fotos não são reenviadas nem reanalisadas.
- Conclusões e recomendações individuais preservam os vínculos com as ocorrências revisadas. Cobertura exata dos IDs, exclusões de recomendações e revisão humana mantidas. Resumos parciais alimentam a análise integrada, sem substituir os textos individuais.
- Etapas válidas concluídas ficam salvas neste computador e podem ser reaproveitadas em nova tentativa com os mesmos dados, instruções, contexto, modelo e revisão. Falhas ou alterações concorrentes preservam a minuta anterior. Não há repetição automática de chamadas.
- Progresso identifica lote e consolidação. A interface explica tempo e consumo da API; novas chamadas consomem créditos. Salvamento aceita minutas maiores, mantendo o formato e o limite de 1.000 ocorrências.
- Manual de uso inclui legenda dos 12 Elementos, identificação visual, distinção de Sistemas envolvidos e orientações de laudos em etapas. Seis manuais revisados visualmente, 104 páginas.
- 492 testes e 10 subtestes aprovados, mais 60 testes direcionados após o ajuste final. Rotas da aplicação verificadas com 35 ocorrências, falha, retomada, preservação da minuta e prévia de 26 páginas, com IA simulada.
- Atualização e recuperação integrais somente 0.28.16 → 0.28.17 → 0.28.16 nas duas edições. Atualizador inalterado. Dezessete bases por edição, 0.27.0 a 0.27.3 e 0.28.4 a 0.28.16, com assinatura e integridade verificadas. Cada release contém 38 anexos: dezessete incrementais, dezessete manifestos, três manuais e lista SHA-256.
- Instaladores completos somente locais. Sem ajuste manual de configuração ou atualização do portal de licenças. Ao retornar à 0.28.16, voltam o fluxo de geração e o limite de salvamento anteriores. Faça backup operacional e confira a minuta completa e uma nova prévia antes de emitir.

## 0.28.16 — publicada em 11/11/2026

- Elemento, Sistemas envolvidos e Localização podem ser alterados sem justificativa, inclusive em ocorrências aprovadas. Os três campos continuam necessários para emitir o laudo.
- Alterações efetivas de Classificação da ocorrência ou Incerteza ou limitação exigem explicação da nova decisão. Salvar sem mudança nesses campos dispensa nova justificativa. Geometrias realmente alteradas continuam exigindo confirmação humana; alterações somente de metadados deixam de ser sinalizadas como mudanças de geometria.
- Descrição editável acima de Observações/Justificativa nas ocorrências dos dois lados do par RGB/térmico. Texto existente, edições e remoção são persistidos; formulários anteriores preservam a descrição. Histórico e proteção contra sobrescrita mantidos.
- Novas sugestões de Elemento pela IA usam a lista atual de 12 opções. Cerâmico e argamassado são sistemas envolvidos. Sem identificação segura, a seleção fica para o revisor. Valores antigos continuam legíveis e não são convertidos automaticamente.
- Cabeçalho completo em Revisão e Análise avulsa, com logo e subtítulo no padrão de Inspeções. Ampliar/Restaurar área de revisão permanece disponível.
- Dezesseis bases por edição: 0.27.0 a 0.27.3 e 0.28.4 a 0.28.15. Cada release inclui dezesseis incrementais, dezesseis manifestos assinados, três manuais e lista SHA-256. Instaladores completos somente locais.
- 478 testes e 10 subtestes aprovados, mais onze testes direcionados após o último ajuste do cartão de Elemento. Atualização e recuperação integrais somente a partir da 0.28.15 nas duas edições; demais bases verificadas por assinatura e integridade. Atualizador inalterado. Seis manuais revisados visualmente, 98 páginas.
- Sem ajuste manual de configuração ou atualização do portal de licenças. Após modificar dados das ocorrências, atualize a minuta e confira nova prévia. Ao retornar à 0.28.15, voltam as regras anteriores de justificativa e apresentação dos campos/cabeçalho.

## 0.28.15 — publicada em 11/11/2026

- Correção da emissão do laudo com responsável pela revisão da inspeção, preservando autores e datas históricos. Campos técnicos ausentes aparecem no checklist, com imagem e ocorrência identificadas.
- Indicadores calculados pela revisão atual, antes ou depois da minuta: Elemento, Sistemas envolvidos e Localização, contagens de ocorrências e campos, links diretos e pendências documentais. Fotos pendentes excluídas e referências do par identificadas separadamente.
- Botão Fotos e Revisão ao lado de Voltar à inspeção; atualização dos indicadores ao retornar após corrigir dados. Confirmações humanas permanecem obrigatórias.
- Contraste corrigido em avisos temporários, cartões de segmentos e status da licença nos temas Claro, Escuro e Sistema. Fotografias, marcações e documentos preservados.
- Quinze bases por edição: 0.27.0 a 0.27.3 e 0.28.4 a 0.28.14. Cada release inclui quinze incrementais, quinze manifestos assinados, três manuais e lista SHA-256. Instaladores completos somente locais.
- 467 testes e 10 subtestes aprovados, mais seis testes direcionados após a atualização das referências de cache. Atualização e recuperação integrais somente a partir da 0.28.14 nas duas edições; demais bases verificadas por assinatura e integridade. Atualizador inalterado. Seis manuais revisados visualmente, 92 páginas.
- Sem ajuste manual de configuração ou atualização do portal de licenças. Após completar campos técnicos, prepare nova minuta e confira a prévia. Ao retornar à 0.28.14, os novos indicadores e as correções de validação/contraste deixam de estar disponíveis.

## 0.28.14 — publicada em 11/11/2026

- Configurações > Aparência com Claro, Escuro e Usar tema do sistema. Preferência individual, propagada às janelas de ocorrências sem recarregar nem descartar edições. Fotos, paletas térmicas, marcações e apresentação dos documentos preservadas.
- Confirmação de fotos sem ocorrências acessível; cabeçalhos compactos, área de revisão ampliável e divisão ajustável no desktop. Controles adaptados a fotos vazias e singular de pendente corrigido.
- Inspeção com indicadores recolhíveis; ações de documentos antes dos campos complementares; formulário de ocorrência com campos roláveis e ações acessíveis.
- Responsável pela execução retirado de Empresa / Introdução e dos novos documentos. Valor legado preservado; mantidos os responsáveis vinculados à inspeção, revisão/relatório e laudo.
- Quatorze bases por edição: 0.27.0 a 0.27.3 e 0.28.4 a 0.28.13. Cada release inclui quatorze incrementais, quatorze manifestos assinados, três manuais e lista SHA-256. Instaladores completos somente locais.
- 455 testes e 10 subtestes aprovados, mais 13 testes direcionados após o ajuste final do aviso de referência. Atualização e recuperação integrais somente a partir da 0.28.13 nas duas edições; demais bases verificadas por assinatura e integridade. Atualizador inalterado. Seis manuais revisados visualmente.
- Sem ajuste manual de configuração ou atualização do portal de licenças. Documentos históricos preservados. Ao retornar à 0.28.13, essa versão ignora o tema e pode exibir novamente o responsável institucional legado em novos documentos.

## 0.28.13 — publicada em 11/11/2026

- Cadastro com campos obrigatórios conforme profissão/função; ID SARPAS obrigatório para operadores, inclusive profissionais que acumulam a função. Outro exige especificação; sem Analista. CPF e contatos opcionais.
- Responsável pela inspeção carrega nome e SARPAS; operador pode ser o mesmo ou outro profissional. Revisor emite o relatório; responsável técnico pelo laudo independente, podendo ser a mesma pessoa com perfil compatível. ART/RRT/TRT conforme cadastro.
- Autoria, geometrias humanas e documentos históricos preservados. Importação remapeia os responsáveis sem duplicação. Novos perfis continuam armazenados após recuperação, mas sua edição e os novos vínculos exigem a 0.28.13.
- Treze bases por edição: 0.27.0 a 0.27.3 e 0.28.4 a 0.28.12. Cada release inclui treze incrementais, treze manifestos assinados, três manuais e lista SHA-256. Instaladores completos somente locais.
- 453 testes e 10 subtestes aprovados; atualização e recuperação integrais somente a partir da 0.28.12 nas duas edições. Demais bases verificadas por assinatura e integridade; atualizador inalterado. Seis manuais revisados visualmente.
- Sem ajuste manual de configuração ou atualização do portal de licenças. Confira os cadastros e selecione os responsáveis na inspeção.

## 0.28.12 — publicada em 11/11/2026

- Responsável pela revisão definido na inspeção, sem preencher o nome em cada ocorrência ou confirmação de foto sem ocorrências. Confirmação humana e histórico de autores/datas preservados.
- Emissor igual ao revisor por padrão, com opção de profissional distinto. Nome do revisor na Identificação do objeto inspecionado, sem repetição nas fichas. Documentos históricos preservados; importação transporta os dois responsáveis.
- Interface com Resumo, Fotos e revisão e Documentos, próxima ação conforme pendências, Mais ações para manutenção/exclusão, lupa inicialmente afastada dos controles e apresentação consistente no editor. Ajuda contextual de processamento e contagem de máscaras corrigida.
- Doze bases por edição: 0.27.0 a 0.27.3 e 0.28.4 a 0.28.11. Cada release inclui doze incrementais, doze manifestos assinados, três manuais e lista SHA-256. Instaladores completos somente locais.
- 441 testes e 10 subtestes aprovados. Atualização e recuperação integrais somente a partir da 0.28.11 nas duas edições; demais bases verificadas por assinatura e integridade. Atualizador inalterado.
- Nas inspeções existentes, selecione o Responsável pela revisão antes de novas confirmações. Sem alteração manual de configuração ou atualização do portal de licenças.

## 0.28.11 — publicada em 10/11/2026

- Confirmação humana de fotos sem ocorrências com nome e data permite inclusão nos documentos. Reprocessamento invalida a confirmação, preservando o histórico. Referências do par permanecem distintas de revisão humana; fotos com ocorrências pendentes continuam excluídas.
- Cada imagem ou par é seguido das respectivas fichas. Localização em negrito abaixo das imagens e como primeiro campo da ocorrência. Ordem natural crescente dentro do conjunto; conjuntos seguem a primeira localização, sem ordem global estrita entre fichas de conjuntos diferentes.
- Correspondência espacial ausente como Não informada; N/A explícito como Não se aplica.
- Onze bases por edição: 0.27.0 a 0.27.3 e 0.28.4 a 0.28.10. Cada release contém onze incrementais, onze manifestos assinados, três manuais e lista SHA-256. Instaladores completos permanecem locais.
- 435 testes e 10 subtestes aprovados. Atualização e recuperação integral somente a partir da 0.28.10 nas duas edições; demais bases verificadas por assinatura e integridade. Atualizador inalterado.
- Sem atualização do portal de licenças ou ajuste manual de configuração. Documentos históricos preservados. Ao retornar à 0.28.10, fotos isoladas confirmadas sem ocorrências deixam de ser elegíveis naquela versão, sem apagar fotos ou dados.

## 0.28.10 — publicada em 10/11/2026

- Relatório e laudo incluem a imagem pareada sem ocorrências como referência quando a outra está completamente revisada e possui ocorrência aprovada ou corrigida, nos dois sentidos RGB/térmica.
- Referência identificada e sem marcações; não conta como ocorrência nem confirma ausência de problemas. Fotos com ocorrências pendentes continuam excluídas. Pacote de fotografias usa a mesma regra.
- Atualização direta das dez bases 0.27.0 a 0.27.3 e 0.28.4 a 0.28.9. Cada release contém dez incrementais, dez manifestos assinados, três manuais e lista SHA-256. Instaladores completos permanecem locais.
- Teste integral de atualização e recuperação somente a partir da 0.28.9, nas duas edições. Demais bases: assinatura e integridade dos pacotes; matriz integral histórica não repetida.
- Sem atualização do portal de licenças ou ajuste manual de configuração. Minutas anteriores podem exigir atualização; documentos históricos emitidos permanecem preservados.

## 0.28.9 — publicada em 08/11/2026

- Botão único Editar ocorrência abre a imagem correspondente em janela própria, com ponto, caixa, máscara, ocorrências existentes, seleção de segmento e lupa.
- Formulário preenchido com classificação, elemento, localização, sistemas envolvidos/Outro, descrição e observações/justificativa. Geometria e dados são salvos juntos; códigos e demais segmentos preservados.
- Mudanças em ocorrências aprovadas exigem nova revisão. Proteção contra sobrescrita por janelas antigas; atualização da tela principal mantém campos ainda não salvos.
- Nove bases por edição: 0.27.0 a 0.27.3 e 0.28.4 a 0.28.8. Cada release inclui nove incrementais, nove manifestos assinados, três manuais e lista SHA-256. Instaladores completos permanecem locais.
- Sem atualização do portal de licenças ou ajuste manual de configuração.

## 0.28.8 — publicada em 08/11/2026

- Relatório e laudo com fichas em ordem natural crescente por Localização: torre, fachada, passada e andar. Sufixo após o andar ignorado; campos vazios ao final; identificadores e vínculos preservados.
- Standard: parâmetros YOLO em Configurações > Processamento, com descrições, listas, validação numérica e confiança por classificação. Aceita 0.25 ou 0,25 e recusa 25 para confiança. Preferências por usuário e aplicação nas próximas análises; sem edição manual de arquivos.
- Atualização direta e retorno nas bases 0.27.0 a 0.27.3 e 0.28.4 a 0.28.7, nas duas edições. Cada release inclui oito incrementais, oito manifestos assinados, três manuais e lista SHA-256. Instaladores completos permanecem locais.
- Não requer atualização do portal de licenças. Revisão humana, geometrias e histórico emitido preservados.

## 0.28.7 — publicada em 07/11/2026

- Janela unificada para criar e complementar ocorrências por Ponto, Caixa ou Máscara, com Localização e Sistemas envolvidos.
- Exibição das ocorrências existentes da imagem ativa, destaque do complemento, opção de mostrar/ocultar e lupa móvel com tamanho e zoom ajustáveis.
- Atualização direta e retorno verificados em cópias isoladas das bases 0.27.0, 0.27.1, 0.27.2, 0.27.3, 0.28.4, 0.28.5 e 0.28.6, nas edições Standard e Parceiro.
- Cada release inclui sete incrementais assinados, sete manifestos, três manuais e uma lista SHA-256. Os 36 anexos foram conferidos por tamanho e hash remoto. Instaladores completos permanecem fora do GitHub.
- O código F001, F002 etc. identifica a ocorrência; a classificação é um campo separado e permanece associada ao registro.

## 0.28.5 — publicada em 04/11/2026

- Laudo de inspeção de fachadas com cobertura, manutenção, documentação, ensaios opcionais e providências por prioridade. Mapa de danos e memorial podem acompanhar o PDF e o ZIP.
- Atualização direta e retorno verificados nas edições Standard e Parceiro a partir de 0.27.0, 0.27.1, 0.27.2, 0.27.3 e da compilação local 0.28.4. Os dez downloads públicos e as assinaturas foram conferidos.
- Categorias novas podem aparecer como indeterminadas na reversão; voltar à 0.28.5 recupera o termo exato dos registros preservados.
- Cada release inclui cinco incrementais, cinco manifestos assinados, três manuais e a lista SHA-256.

## 0.27.3 — publicada em 31/10/2026

- Versão de continuidade para testar o aviso de atualização ao iniciar a 0.27.2; sem nova mudança funcional.
- Comportamento da 0.27.2 aprovado pelo responsável. Publicação da 0.27.3 autorizada.
- Atualização e retorno dos seis caminhos aprovados em cópias isoladas; consulta pública, assinatura e download integral verificados sem autenticação.
- Incrementais diretos desde 0.27.0, 0.27.1 e 0.27.2 nas duas edições.
- Instaladores completos compilados localmente; distribuição pelo responsável. Nenhum completo ou parte anexado às novas releases.
- Releases contêm apenas incrementais assinados, manuais e hashes, sem links para instaladores completos.

## 0.27.2 — publicada em 31/10/2026

- Consulta de atualizações na inicialização, em segundo plano.
- Janela de aviso com Atualizar agora e Mais tarde quando houver pacote compatível.
- Abertura do atualizador pela janela principal com confirmação e fechamento seguro do aplicativo ocioso.
- Operações em andamento impedem o fechamento; cancelar UAC mantém o aplicativo utilizável. Outras sessões exigem fechamento manual.
- Standard compilado pelo responsável, com link OneDrive nas notas.
- Deltas diretos das bases 0.27.0 e 0.27.1 validados nas duas edições, incluindo retorno. Publicação autorizada pelo responsável.
- Consulta pública, assinatura e download dos quatro pacotes verificados sem autenticação.

## 0.27.1 — publicada em 31/10/2026

- Versão visível no título da janela desktop para conferir atualização.
- Validação do pacote incremental 0.27.0 para 0.27.1 e retorno.
- Standard compilado pelo responsável, com link do instalador no OneDrive nas notas da release.
- Atualização real e retorno validados localmente nas duas edições; pacotes assinados publicados nas releases.
- Sem alteração de formato de dados ou protocolo de licença. Disponível aos clientes compatíveis desde a 0.27.0, por autorização do responsável.
- Consulta pública, assinatura e download integral dos dois deltas verificados sem autenticação.

## 0.27.0 — publicada em 31/10/2026

- Instalador completo inicial com utilitário independente de atualização e recuperação.
- Próximas atualizações podem conter somente arquivos modificados, com manifesto assinado e verificação de integridade.
- Retorno à versão anterior dos arquivos do programa; dados e fotos não são restaurados pelo atualizador.
- Consulta manual, separada por edição, sem credencial GitHub no cliente.
- Instalações anteriores a 0.27.0 precisam do instalador completo. Não há pacote incremental inicial.
- Publicação autorizada após confirmação de teste funcional pelo responsável. Arquivos conferidos por tamanho e SHA-256.
- Manifestos preservam o estado da preparação original; aceite posterior registrado nas notas das releases.

## 31/10/2026 — preparação do canal

- Definida separação entre código privado e distribuição pública.
- Convenção de versões separadas para Padrão e Parceiro.
- Definida preservação das entregas anteriores e orientação de recuperação.
- Nenhum instalador homologado ou atualização automática anunciado nesta etapa.
