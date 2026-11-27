# Relatório de Sessão

Inspirado no artigo de John Bach sobre Session-Based Test Management (2001).

| Data e Hora do Início | Nome do Testador | Módulo |
| --- | --- | --- |
| 24 de novembro de 2026 21:32 | Anderson Guttierres Figueira | Cadastrar adotantes |

## Test Charter

*Explore* a funcionalidade de Cadastrar Adotantes

*Com* as Heurísticas de Sabedoria em Testes com foco em Adotar a Abordagem Contrária, Tipos de Dados e Testes de Strings com foco em evitar ataques via input.

*Para descobrir* se o software lida bem com situações onde o usuário tenta ações contrárias às regras de negócios e se os campos atendem ao comportamento referente a strings e dados estabelecidos.

## Tamanho da Sessão

45 minutos

## Notas\*

- (I) Consegui cadastrar um e-mail que tinha somente letras maiúsculas.
- (I) Deixou cadastrar número de telefone com letras.
- (I) Deixou cadastrar nome de adotante com mais de 1000 caracteres.
- (I) Deixou cadastrar cidades com nomes com caracteres especiais.
- (I) Deixou cadastrar telefone com caracteres especiais no telefone.
- (R) Aplicação suscetível a ataques pelos não tratamentos dos campos.
- (I) Os testes foram realizados na API e na Web (frontend).

*(\*) Podem ser (I)nformações ou (R)iscos.*

## Defeitos

1. O sistema não deveria permitir o cadastramento de e-mails com letras maiúsculas.
2. Não há tratamentos em todos os campos para caracteres especiais (\*, ?, /,) (H – Ataques de Tipos de Dados – Caracteres Especiais no nome)
   - Vide Defeito – US01-CT04-B01 (DEF-001, registrado nas Issues do repositório)
3. Nome longo grudado quebra leiaute (H – Ataques de Tipos de Dados – Sem Espaços)
   - Vide defeito: US01-CT05-B02
   - Texto usado no teste:

     ```text
     hhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhdssdfsdfsa´fjasfjasdkfjsdaklçfjasdklçfjsdalçkfjsdlçfjklçsdjfasdlçkjfsadklçjfsdçkljfsdlçkjfsdlçkjflçsdkjfslçdkjflçskdjfçklsdjflçkasdjflçskadjflçksdjflskçadfjsdklçafjsadklçfjsdlçkfjsklçdfjçklsdfjlçksadjflçasdkjfsdlçkjfslçdkfjsldçjflçsdkajflçsdkjfçlsdkjflçksdjfkfjdsdlfhsdkajfhhsadkfhsadkfhasklfhasklfhasdhjfaslkfhlksjfjhsdklfhsdlkjfhdljkfhasldkhalskjdfhklsdhfierythflksjdfhsdkojfhkljsdhflksdjahfsdlkjfhdslkjfhdlkjhfklsdjafhskadhfkasdhflkasdhfklsahflsknkmxcvbxdmknbvkjlhfweipjfhsadipfhuiosadhfiohfoisdhfisdohfoishfsdklhflsadkhfsdlhflksdjhflsdkjhflksdjhflksdhflskdfhdlskfhsdklfhslsdkhflkjsdfhdlskfhdklshfaklsfhaklshdfklasdhflkashflkasdhfklasdhfasdfsda7667f+7sd67fsd6a+f7asd6+f7sad67+fasd+f7sd+67f+sd7f+sad7f6+das7f+sd6f7sda+f7sd67f6asd+7f6+asd7f+sd6a7f6+as7f9s+ad7f+sda7f+asd7f9+sda7fsdfdsfd4f9+ds7f9+sda7f+97asdf+97ds+9f7sda+f7das+97f9+sda7f+9asd7fsd+97f+sad7f+sda7f+sd7f+9asd7f+sda7f+das7f+asd7f+sda7f+sa7f+asd7fas+f7+asf7+as7fas+7fdas+7fa+s7f+as77f+as7
     ```
4. Após transferir R$ 20 da Ana para o Carlos, o saldo de ambos continuaram o mesmo

## Perguntas

1. Deveria ser possível cadastrar e-mail com letras maiúsculas?
2. Deveria ser possível cadastrar telefone com letras e/ou caracteres especiais?
3. Deveria ser possível cadastrar cidades com caracteres especiais?
4. O campo nome não deveria ter limitação de caracteres?
5. Deveria ser possível cadastrar nomes com números e/ou caracteres especiais?
