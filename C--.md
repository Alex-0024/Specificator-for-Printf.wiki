```
string strSpecificator; // строковый объект, в которой будет формироваться спецификатор
                        // и указатель на который будет возвращать функция makeSpecificator

const char* makeSpecificator(double a) // где a вещественное число, для которого необходимо сформировать спецификатор формата для printf
{
    char strNumDouble[40] = {};
    sprintf(strNumDouble, "%.9f", a); // преобразование вещественного числа в строку с точностью "%.9f"
                                      // - где 9 это количество знаков после запятой
    #ifdef DEBUG
        printf("strNumDouble %s\n", strNumDouble);
    #endif // DEBUG
    int numPoint = 0;
    for (int i = 0; i < 30; i++)
    {
        if(strNumDouble[i] == '.')
        {
            numPoint = i;
            break;
        }
    }

    string strAfterProcessing = &strNumDouble[numPoint];
    #ifdef DEBUG
        cout << strAfterProcessing << endl;
    #endif // DEBUG
    int razr = 0;
    for (int i = strAfterProcessing.size() - 1; i >=0 ; i--)
    {
        if (strAfterProcessing[i] > '0' && strAfterProcessing[i] <= '9')
        {
            razr = i;
            break;
        }
    }

    strSpecificator = "%." + to_string(razr) + "f";
    #ifdef DEBUG
        cout << strSpecificator << endl;
    #endif // DEBUG
    
    return strSpecificator.c_str();
}
```