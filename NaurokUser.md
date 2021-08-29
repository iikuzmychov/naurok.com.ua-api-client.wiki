## Определение
Пространство имён: [KuzCode.NaurokApiClient](https://github.com/IhorKuzmichov/KuzCode.NaurokApiClient/tree/master/KuzCode.NaurokApiClient)  
Наследование: [object](https://docs.microsoft.com/en-us/dotnet/api/system.object?view=net-5.0) → NaurokUser

Класс для взаимодействия с API сайта "На Урок", доступным любому пользователю, включая неавторизованных.
```csharp
public class NaurokUser
```
## Конструкторы
| Конструктор| Описание |
| --- | --- |
| [NaurokUser()](#) | Конструктор по умолчанию |
| [NaurokUser(HttpClientHandler handler)](#) | Конструктор со специальным обработчиком |

## Методы
| Метод| Описание |
| --- | --- |
| [GetSessionAsync(long)](#) | Получить сессию выполнения теста |
| [EndSessionAsync(long)](#) | Завершить сессию выполнения теста |
| [SaveAnswerAsync(long,  long, QuestionType, int, long[], bool, string?)](#) | Сохранить ответ на вопрос |
| [SaveAnswerAsync(long, QuestionInfo, long[], bool, string?)](#) | Сохранить ответ на вопрос |
| [SaveAnswerAsync(TestPassingSession, long, long[], string?)](#) | Сохранить ответ на вопрос |
| [GetFlashCardsAsync(long, string)](#) | Получить флеш-карты |
| [GetMatchGameCardsAndBestAsync(long, string)](#) | Получить карточки игры на сопостовление вопросов с ответами и лучшую (наименьшую) длительность игры |
| [GetMatchGameCardsAsync(long, string)](#) | Получить карточки игры на сопостовление вопросов с ответами |
| [SaveMatchGameResultAsync(long, TimeSpan, string)](#) | Сохранить результат прохождения игры на сопоставления вопросов с ответами |