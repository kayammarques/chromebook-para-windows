# Chromebook para Windows | Chromebook to Windows

Guia prático ilustrado em português, baseado na conversão real de um HP Elite c1030 Chromebook (placa **JINLON**) para Windows 11, realizada por **Kayam Marques**.

## Baixe o guia / Download

[**Guia em PDF — português**](Guia_Chromebook_para_Windows.pdf) (8 páginas)

## O que você encontrará

- Como pesquisar a compatibilidade de seu Chromebook antes de modificar o firmware.
- Backup do ChromeOS, firmware original e planejamento da recuperação.
- Instalação do UEFI MrChromebox e do Windows.
- Instalação de drivers e diagnóstico de dispositivos.
- Ajustes de touchpad no modo tablet e suspensão.
- Relato do desenvolvimento e teste do leitor de impressão digital.

## Resultados observados no HP JINLON

| Componente | Resultado relatado |
|---|---|
| Windows 11, SSD NVMe e vídeo interno/externo | Funcionando |
| Áudio, microfone, câmera e touchscreen | Funcionando nos testes |
| Bluetooth e mouse Logitech | Funcionando nos testes |
| Touchpad e rotação | Funcionando; ajuste específico no modo tablet |
| USB-C (vídeo e carregamento) | Funcionando |
| Teclas de brilho e volume | Funcionando |
| Leitor de impressão digital | Funcionou em uma unidade após adaptação experimental do driver |
| Suspensão | Problema de retomada; hibernação usada como alternativa |
| TPM | Não reconhecido como funcional pelo Windows |

## Atenção

O guia não é uma garantia de compatibilidade universal. A alteração do firmware pode apagar dados e inutilizar o equipamento. Confira a placa exata, preserve o firmware original e consulte os requisitos oficiais do Windows. O caso relatado teve Secure Boot desligado e TPM não reconhecido. O driver biométrico experimental usa assinatura de teste e não deve ser utilizado para autenticação de produção ou em equipamentos com dados sensíveis.

## Projetos e documentação

- [MrChromebox — dispositivos compatíveis](https://docs.mrchromebox.tech/docs/supported-devices.html)
- [Chrultrabook — instalação do Windows](https://docs.chrultrabook.com/docs/installing/installing-windows.html)
- [CoolStar — guias e drivers](https://coolstar.org/chromebook/windows-install.html)
- [Microsoft — requisitos do Windows 11](https://learn.microsoft.com/en-us/windows/whats-new/windows-11-requirements)
- [CrosFP JINLON — código-fonte experimental](https://github.com/kayammarques/crosfp-jinlon)

## English summary

This Portuguese-language illustrated guide documents one real HP Elite c1030 (JINLON) conversion to Windows 11. It covers compatibility research, backups, UEFI firmware, Windows installation, drivers and troubleshooting. Bluetooth and a Logitech mouse were tested successfully. The experimental fingerprint driver worked on one machine, but is not suitable for production authentication. TPM was not recognized as functional and Secure Boot was disabled. Results vary by board/model. Follow the official Windows requirements and model-specific firmware documentation.

**Autor / Author:** Kayam Marques · 25/12/2026

Contribuições e experiências com outros modelos são bem-vindas na seção Issues. Projeto comunitário independente, sem afiliação com HP, Google ou Microsoft.
