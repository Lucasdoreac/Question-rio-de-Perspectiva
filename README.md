# Mapeamento de Perspectiva

Como você navega a era da sobrecarga.

**Isto não é um teste nem uma avaliação clínica.** Não há resposta certa, pontuação total, ranking ou perfil. As seis dimensões são convites à reflexão; o resultado pode não representar você.

**[Abrir o mapeamento publicado](https://lucasdoreac.github.io/Question-rio-de-Perspectiva/)**

**Painel opcional:** [missões e progresso manual](missoes-progresso.html). Ele é independente do questionário e salva apenas marcações locais neste navegador.

## O que este projeto faz

Uma página HTML estática apresenta 24 afirmações — quatro para cada uma de seis dimensões — numa escala de cinco alternativas. Ao terminar, a página calcula no próprio navegador uma posição descritiva por dimensão e mostra um texto associado. É possível voltar à afirmação anterior e refazer o questionário.

As dimensões e polos são: diante da incerteza (busca fechar / tolera o aberto); diante do volume (mergulha / filtra); diante do conflito (aproxima / afasta); origem da orientação (própria análise / pessoa ou veículo de confiança); ritmo (tempo real / deixa decantar); sensação de agência (foco no alcance / foco na estrutura).

**O cálculo não é um diagnóstico nem uma medida validada.** As afirmações, agrupamentos e faixas de interpretação foram criados para este projeto e não foram validados psicometricamente. Não use o resultado para inferir saúde, capacidade, identidade ou comportamento futuro de alguém.

## Executar localmente

Não há dependências de instalação, etapa de compilação, `package.json`, servidor de aplicação ou conta. O projeto é HTML, CSS e JavaScript no navegador.

```bash
git clone https://github.com/Lucasdoreac/Question-rio-de-Perspectiva.git
cd Question-rio-de-Perspectiva
```

Abra `index.html` num navegador moderno. As imagens são arquivos locais referenciados por `images/`, portanto mantenha essa pasta ao copiar a página.

Como alternativa, sirva a pasta para testar como um site estático:

```bash
python3 -m http.server 8000
```

Acesse `http://localhost:8000/` e interrompa o servidor com `Ctrl+C` quando terminar.

## Privacidade e rede

O código do questionário não contém chamadas de API, envio de respostas, conta, cookies, analytics nem armazenamento persistente das respostas. As respostas ficam em memória na aba e são apagadas ao refazer ou fechar/recarregar a página.

**Ressalva importante:** a versão auditada importa fontes de `fonts.googleapis.com` e `fonts.gstatic.com`. Ao abrir a página com conexão, o navegador faz requisições a esses domínios para obter as fontes; como em qualquer acesso web, os provedores recebem metadados técnicos da conexão. A inspeção do código não encontrou envio das respostas nessas requisições. Portanto, “nada sai do navegador” é amplo demais sem qualificação. Para evitar essa dependência de terceiros, seria necessário remover essas importações ou hospedar fontes localmente.

## Apoios e limites

O README e a página do projeto citam trabalhos e levantamentos relacionados aos temas, mas isso não valida este questionário. As fontes e as ressalvas permanecem apresentadas na própria página. Uma associação de um tema a literatura publicada não demonstra que os itens ou faixas deste projeto tenham validade científica.

## Contribuições

Correções podem ser registradas em [Issues](https://github.com/Lucasdoreac/Question-rio-de-Perspectiva/issues). Ao sugerir mudanças, preserve a distinção entre ferramenta de reflexão e instrumento validado.

## Licença

[CC BY-SA 4.0](LICENSE). Consulte o arquivo da licença para os termos completos.

---

Faz parte de um acervo sobre raça, classe, gênero e alienação: [lucasdoreac.github.io](https://lucasdoreac.github.io/).
