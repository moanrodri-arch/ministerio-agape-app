MINISTÉRIO ÁGAPE — VERSÃO 10 (PWA + SUPABASE)

Esta versão preserva a estrutura da V9 e acrescenta:
- Registros dos cultos: galeria pública de fotos e vídeos.
- Pastor e secretário podem enviar vários arquivos, com título e data do culto.
- Membros e visitantes podem visualizar e baixar os registros publicados.
- Os atalhos de sábado, quarta e domingo passam a mostrar também as escalas cadastradas em service_scales.
- Migração SQL unificada para criar public_programs caso ainda não exista, liberar a leitura pública das escalas e configurar a galeria.

Arquivos principais:
- index.html: aplicativo
- config.js: configuração pública existente do Supabase
- supabase_v10_registros.sql: migração completa do banco (executar uma vez)
- manifest.webmanifest e sw.js: instalação/cache PWA
- assets/logo.jpg: logotipo

IMPORTANTE:
A execução do SQL e a publicação do pacote na Vercel são etapas separadas e precisam ser feitas no painel do projeto Supabase/Vercel já conectado.
