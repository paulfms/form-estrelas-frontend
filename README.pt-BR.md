# Estrelas do Amanhã

[English](./README.md) · **Português** · [Demonstração](https://paulfms.github.io/projeto-form-estrelas-frontend/)

## Sobre

Formulário de matrícula escolar que reúne os dados da criança, o endereço, as informações do responsável e as preferências de matrícula. O projeto implementa a interface de preenchimento.

## Capturas em diferentes dispositivos

![Estrelas do Amanhã · Desktop](./docs/screenshots/desktop.jpg)

| Tablet | Celular |
| --- | --- |
| ![Estrelas do Amanhã · Tablet](./docs/screenshots/tablet.jpg) | ![Estrelas do Amanhã · Celular](./docs/screenshots/mobile.jpg) |

## Tecnologias e estrutura

| Local | Responsabilidade |
| --- | --- |
| [`index.html`](./index.html) | Fieldsets e rótulos HTML agrupam as perguntas. Campos obrigatórios e de e-mail usam a validação nativa do navegador. |
| [`styles`](./styles) | As folhas de estilo definem o layout do formulário e os estados dos campos e controles de seleção. |

[Notas e agradecimentos originais do projeto](https://github.com/paulfms/projeto-form-estrelas-frontend/blob/2a1bebd8a7a0b384456d0fd10f567b9e51945a7f/README.md)

## Como testar localmente

Na raiz do repositório, sirva os arquivos com Python 3 e abra <http://localhost:8000>.

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Percorra os campos com Tab e informe um e-mail inválido para conferir a validação nativa antes do envio.
