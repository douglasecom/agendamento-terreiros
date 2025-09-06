# Sistema de Agendamento - Tenda Espírita São João Batista de Umbanda

Sistema completo de agendamento de reuniões espirituais com integração WhatsApp via Make.com.

## 🚀 Funcionalidades

### Para Usuários
- ✅ Agendamento de reuniões semanais (terças-feiras)
- ✅ Sistema de rotatividade automática (8 dias entre participações)
- ✅ Lista de espera automática
- ✅ Confirmação via WhatsApp
- ✅ QR Code para acesso
- ✅ Histórico de participações

### Para Administradores
- ✅ Painel administrativo completo
- ✅ Gerenciamento de reuniões e usuários
- ✅ Relatórios em CSV e PDF
- ✅ Configurações personalizáveis do terreiro
- ✅ Integração WhatsApp Business
- ✅ Sistema de senhas em 3 níveis
- ✅ Exportação de dados (CSV/PDF)
- ✅ Estatísticas em tempo real
- ✅ Criação de reuniões especiais
- ✅ Limpeza automática de dados

## 🔧 Configuração Make.com

### 1. Configurar Conta GupShup

1. **Criar Conta GupShup**:
   - Acesse [GupShup](https://www.gupshup.io/) e crie uma conta
   - Configure seu WhatsApp Business API
   - Obtenha suas credenciais: API Key, App ID e WABA ID

2. **Configurar WhatsApp Business**:
   - Vincule seu número WhatsApp Business à conta GupShup
   - Aguarde aprovação do Facebook/Meta
   - Configure templates de mensagem se necessário

### 2. Configurar no Sistema

1. **Acesse o painel administrativo**: `/admin`
2. **Login com senha nível 1**: `88456869Wd!`
3. **Vá em Configurações WhatsApp**
4. **Insira suas credenciais GupShup**:
   - API Key
   - App ID  
   - WABA ID
5. **Clique em "Testar e Conectar WhatsApp"**

## 🔐 Sistema de Segurança

### Hash de Senhas
- ✅ **Senhas com hash bcrypt**: Todas as senhas são armazenadas com hash seguro (salt rounds: 12)
- ✅ **Autenticação server-side**: Login processado via Supabase Edge Function
- ✅ **Compatibilidade**: Sistema suporta senhas antigas em texto simples durante migração
- ✅ **Níveis de acesso**: 3 níveis de administração com senhas independentes
- ✅ **Recuperação de senha**: Sistema seguro de tokens com expiração de 1 hora
- ✅ **Validação robusta**: Critérios de senha forte obrigatórios

### Geração Segura de Senhas de Agendamento
- ✅ **Geração server-side**: Senhas geradas via função PL/pgSQL no Supabase
- ✅ **Formato padronizado**: 3 letras maiúsculas + 3 números (ex: ABC123)
- ✅ **Unicidade garantida**: Sistema verifica duplicatas antes de gerar
- ✅ **Trigger automático**: Senhas geradas automaticamente no `INSERT`
- ✅ **Índice otimizado**: Consultas de unicidade são rápidas
- ✅ **Fallback seguro**: Sistema tem limite de tentativas para evitar loops

### Migração de Senhas
- Senhas existentes em texto simples continuam funcionando
- Novas senhas são automaticamente armazenadas com hash
- Recomenda-se atualizar todas as senhas para ativar o hash completo

### Recuperação de Senha
- ✅ **Tokens seguros**: Gerados com crypto.randomUUID() duplo
- ✅ **Expiração**: Tokens expiram em 1 hora
- ✅ **Envio via WhatsApp**: Link enviado automaticamente se configurado
- ✅ **Limpeza automática**: Tokens antigos são removidos automaticamente
- ✅ **Validação forte**: Senhas devem ter 8+ caracteres, maiúscula, minúscula, número e símbolo
## 📱 Níveis de Acesso

### Nível 1 - Dono do Sistema
- **Senha**: `88456869Wd!`
- **Acesso**: Total ao sistema e configurações

### Nível 2 - Administrador Geral  
- **Senha**: `tenda2024`
- **Acesso**: Gerenciamento de reuniões e usuários

### Nível 3 - Terreiros Individuais
- **Senha**: Personalizada (definida no cadastro)
- **Acesso**: Apenas seu terreiro específico

## 🗓️ Calendário de Reuniões

### Padrão Fixo (Terças-feiras):
- **05/08/2025** - Caboclos
- **12/08/2025** - Pretos Velhos  
- **19/08/2025** - Caboclos
- **26/08/2025** - Kiumbas
- **02/09/2025** - Caboclos
- *Ciclo se repete...*

### Regras de Agendamento:
- ✅ **Abertura**: 15h após cada reunião
- ✅ **Fechamento**: 2h antes do portão (17h)
- ✅ **Bloqueio**: 8 dias entre participações (30 dias para Kiumbas)
- ✅ **Vagas**: 30 por reunião + lista de espera

## 🔗 URLs Importantes

- **Site Principal**: https://agendamentotesjbu.netlify.app
- **Painel Admin**: https://agendamentotesjbu.netlify.app/admin
- **Agendamento**: https://agendamentotesjbu.netlify.app/agendamento

## 📲 Para Criar APK Mobile

```bash
# Instalar Expo CLI
npm install -g @expo/cli

# Criar projeto React Native
npx create-expo-app TerreirApp --template

# Configurar sincronização com Supabase
# Usar mesmas credenciais e endpoints
```

## 🛠️ Tecnologias

- **Frontend**: React + TypeScript + Tailwind CSS
- **Backend**: Supabase (PostgreSQL)
- **Hosting**: Netlify
- **WhatsApp**: Make.com + WhatsApp Business API
- **Routing**: React Router DOM
- **PDF/CSV**: jsPDF + html2canvas

## 📞 Suporte

Para suporte técnico, entre em contato via WhatsApp configurado no sistema.

---

**Desenvolvido com ❤️ para a comunidade espiritual**