# Подключение каналов и CRM

Подключай сам в кабинете https://app.suvvy.ai через браузер. Прочитай инструкцию сейчас (она обновляется), выполни шаги, проверь, что сохранилось. От человека — вход в его аккаунт, код, QR, ключ и «да» перед включением для настоящих клиентов. Браузера нет — веди по одному шагу: сказал → дождался «сделал» → следующий.

Систему записи и CRM подключай при сборке, до проверок. Каналы с клиентами — после проверок, пройденных на нынешней версии агента. Открытый канал (виджет сайта, бот, по ссылке) не включай без предела сообщений (`build.md`, кабинет) и запаса на балансе хотя бы на неделю: посчитай по цене ответа из прогона и скажи владельцу, на сколько разговоров хватит. Сначала предложи тестовый канал или нерабочее время, затем отправьте вместе одно пробное сообщение.

| Куда | Инструкция |
|---|---|
| Telegram-бот | https://docs.suvvy.ai/ru/kanaly/messendzhery/telegram |
| Telegram, личный аккаунт | https://docs.suvvy.ai/ru/kanaly/messendzhery/telegram-lichnyi-akkaunt |
| WhatsApp | https://docs.suvvy.ai/ru/kanaly/messendzhery/whatsapp |
| MAX | https://docs.suvvy.ai/ru/kanaly/messendzhery/max |
| ВКонтакте | https://docs.suvvy.ai/ru/kanaly/socialnye-seti/vk |
| Авито | https://docs.suvvy.ai/ru/kanaly/marketpleisy/avito |
| Циан | https://docs.suvvy.ai/ru/kanaly/marketpleisy/cian |
| Виджет на сайт | https://docs.suvvy.ai/ru/kanaly/chaty-dlya-saita/savvi-vidzhet |
| amoCRM | https://docs.suvvy.ai/ru/kanaly/crm-sistemy/amocrm |
| Битрикс24 | https://docs.suvvy.ai/ru/kanaly/crm-sistemy/bitriks24 |
| GetCourse | https://docs.suvvy.ai/ru/kanaly/crm-sistemy/getcourse |
| YCLIENTS | https://docs.suvvy.ai/ru/integracii/sistemy-bronirovaniya/yclients |
| Altegio | https://docs.suvvy.ai/ru/integracii/sistemy-bronirovaniya/altegio |
| МедФлекс | https://docs.suvvy.ai/ru/integracii/sistemy-bronirovaniya/medfleks |
| Google Календарь | https://docs.suvvy.ai/ru/integracii/kalendari/google-kalendar |
| Всё остальное | https://docs.suvvy.ai/ru |

## Телефон клиента, который уже известен

Не заставляй агента просить номер, если канал его передаёт:
- **WhatsApp и личный Telegram:** в настройках канала включи передачу номера собеседника агенту. Затем посмотри `get_instance_available_variables`: появилась переменная с номером — добавь в инструкцию «Телефон клиента: {{ [переменная] }}. Он есть — не спрашивай, передай его в заявке. Пусто — попроси».
- **Авито, ВКонтакте, Instagram:** номера нет. Клиент не хочет его давать — контактом считай этот чат: разреши в описании поля «пишет в [название канала]» и скажи владельцу отвечать там.

Личный Telegram и WhatsApp платные по дням. Цену возьми из руководства и получи «да» до подключения. Без сообщений 7 дней такой канал отключается сам: предупреди.

## Сервиса нет в списке

1. Найди официальную документацию его API. Нет открытого API — скажи прямо и предложи заявку сообщением сотруднику.
2. Отправить или получить данные из сервиса — действие с вебхуком: https://docs.suvvy.ai/ru/deistviya/veb-khuki
3. Принимать сообщения из своего канала — персональный канал: https://docs.suvvy.ai/ru/kanaly/personalnyi-kanal-api
4. Проверь один запрос через `test_webhook_action` на тестовых данных. Он выполняется по-настоящему.
5. Ключ доступа человек вставляет сам в кабинете.
