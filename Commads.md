# Commands

## Použití commandu bez parametru

  - Ukázka zjednodušené verze [RelayCommandu](https://github.com/ekral/A3AFW/blob/master/WpfAppStudents/RelayCommand.cs), která jen volá metodu bez parametru pomocí delegáta.

```XAML
<Button Command="{Binding CommandNovyStudent}" Content="Vytvoř nového studenta"/>
```
```c#
private Action _action;  

public void Execute(object parameter)
{
    _action?.Invoke();
}
```
```c#
public class Data : ViewModelBase
{
    public RelayCommand CommandNovyStudent { get; set; }

    public Data()
    {
        CommandNovyStudent = new RelayCommand(OnNovyStudent);
    }

    private void OnNovyStudent()
    {
        // Pridani noveho studenta
    }
}
```
## Použití commandu s parametrem

- Ukázka použití [RelayCommandu](https://github.com/ekral/A3AFW/blob/master/WpfAppCounter/RelayCommand.cs) atributu **CommandParameter** pro předávání parametrů
```XAML
<Button Content="Přičti 1" Command="{Binding CommandZmena}" CommandParameter="1" />
```
```c#
private Action<object> _action;

public void Execute(object parameter)
{
    _action?.Invoke(parameter);
}
```
