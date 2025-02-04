```
char strSpecificator[10] = {}; // массив символов, в который будет формироваться спецификатор
                               // и указатель на который будет возвращать функция makeSpecificator

char* makeSpecificator(double a) // где a вещественное число, для которого необходимо сформировать спецификатор формата для printf
{
    char strNumDouble[30] = {};
    sprintf(strNumDouble, "%.9f", a); // преобразование вещественного числа в строку с точностью "%.9f"
                                      // где 9 это количество знаков после запятой
    #ifdef DEBUG
        printf("strNumDouble %s\n", strNumDouble);
    #endif // DEBUG
    int numPoint = 0;
    char strAfterProcessing[30] = {};
    for (int i = 0; i < 30; i++)
    {
        if(strNumDouble[i] == '.')
        {
            numPoint = i;
            break;
        }
    }

    sprintf(strAfterProcessing, "%s", &strNumDouble[numPoint]);
    #ifdef DEBUG
        printf("strAfterProcessing %s\n", strAfterProcessing);
    #endif // DEBUG
    int razr = 0;
    for (int i = 29; i >=0 ; i--)
    {
        if (strAfterProcessing[i] > '0' && strAfterProcessing[i] <= '9')
        {
            razr = i;
            break;
        }
    }

    char strNumSpecif[3] = {};
    sprintf(strNumSpecif, "%d", razr);
    sprintf(strSpecificator, "%s" , "%.");
    strcat(strSpecificator, strNumSpecif);
    strcat(strSpecificator, "f");

    return strSpecificator;
}
```