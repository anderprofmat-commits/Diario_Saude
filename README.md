# Diário de Saúde

Aplicação web responsiva em português, sem servidor de dados e sem dependências externas. Registre várias medições diárias de pressão sistólica/diastólica e frequência cardíaca opcional, temperatura média **ambiental** (entrada manual), qualidade e dificuldade para iniciar o sono, duração e observações.

## Uso

Abra pelo endereço HTTPS publicado. Na primeira visita, crie uma senha de oito ou mais caracteres. Os registros ficam cifrados no armazenamento do navegador (AES-GCM, chave derivada por PBKDF2-SHA256 com 310 mil iterações). Nenhuma medição é transmitida ao servidor. Bloqueie a tela ao terminar; ela também bloqueia após 15 minutos sem interação. Não há sincronização automática. Limpar os dados do navegador remove os registros; faça backups regularmente e guarde a senha em local seguro. Restaurar um backup substitui os dados atuais após confirmação. PDF e CSV não são criptografados.

O aplicativo não fornece diagnóstico, classificação médica ou orientação de tratamento. O PDF apresenta médias aritméticas das medições de pressão e FC disponíveis; temperatura e horas de sono têm média dos dias informados. Os gráficos de pressão usam médias por dia. Os intervalos sem registros não são preenchidos com zeros.

## Executar localmente

```sh
python3 -m http.server 4173 --directory public
```

Abra `http://localhost:4173`. Web Crypto requer HTTPS ou localhost.

## Publicar no Render

Use um repositório separado no GitHub (pode ser privado). Os arquivos de código não devem conter dados reais. No Render, crie um **Static Site**, conecte o repositório, deixe o diretório raiz padrão, use `echo "Diário de Saúde pronto"` como Build Command e `public` como Publish Directory. Também é possível utilizar o Blueprint `render.yaml`. Não há banco de dados ou infraestrutura paga necessária para o funcionamento.

## Testes

Verifique criação de senha, registro/edição, histórico, relatório PDF, backup, restauração e bloqueio. Não use informações de saúde reais para testes automatizados.
