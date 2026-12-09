# Baseline de engenharia: Mobile Console Viewer

> Documento de manutenção baseado nos artefatos e no escopo descritos no repositório. Não equivale a certificação, auditoria de segurança ou validação independente.

## Identificação e maturidade
- **Projeto:** Mobile Console Viewer
- **Maturidade observada:** Fork e demonstração web
- **Responsável:** Impulso Digital Soluções em IA
- **Repositório:** https://github.com/felipetjmg1-bit/Mobile-Console-Viewer

## Escopo verificável
Ferramenta estática de depuração que intercepta métodos console e exibe logs no navegador, com timestamp, contagem, limpeza e exportação. É fork de projeto upstream.

## Arquitetura observável
HTML; CSS; JavaScript.

## Instalação e execução
Use os pré-requisitos e comandos do [README](../README.md). Se algum passo não estiver documentado, registre-o como pendência em vez de presumir uma instalação funcional.

## Plano mínimo de validação
Testar console.log/error/warn/info, limpeza, exportação, restauração dos métodos originais e comportamento em navegadores móveis.

## Segurança, privacidade e limites
Preservar licença/créditos upstream; evitar registrar tokens, dados pessoais ou conteúdo sensível nos logs.

## Critérios de versão
- [ ] Instalação limpa reproduzível.
- [ ] Testes automatizados executados, com resultado registrado.
- [ ] Configuração e segredos documentados com segurança.
- [ ] Dados de demonstração e dependências externas identificados.
- [ ] Changelog, versão e rollback preparados.
- [ ] Evidências de execução sem credenciais ou dados pessoais.

## Manutenção
Atualize este documento quando houver mudanças verificadas. Separe sempre o que está **planejado**, **implementado**, **testado** e **validado externamente**.
