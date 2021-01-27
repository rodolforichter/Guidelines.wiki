Pascal Case, Camel Case, Notação Húngara e outros
1.0. Utilização
Utilize Pascal Case para nomes de Classes, Métodos e Propriedades.

    👍
    public class PascalCase
    {
        private object Property { get; set; }
        public PascalCase()
        {
        }

        public void GetSomething() { }
    }
    🤢
    public class camelCase
    {
        private object property { get; set; }
        public camelCase()
        {
        }

        public void getSomething() { }
    }

Utilize Camel Case para Variáveis Locais e Argumentos de Métodos.

    👍
    public class PascalCase
    {
        private object Property { get; set; }
        public PascalCase()
        {
        }

        public void GetSomething(string camelCase) {
            var aux = string.Empty;
        }
    }
    🤢
    public class PascalCase
    {
        private object Property { get; set; }
        public PascalCase()
        {
        }

        public void GetSomething(string CamelCase) {
            var AUX = "";
        }
    }
Utilize Pré Defined Types ao invés de System Types.

    👍
    public class PascalCase
    {
        private int _maxValue;
        public PascalCase()
        {
        }

        public string GetSomething(double value) {
            return value.ToString();
        }
    }
    🤢
    public class PascalCase
    {
        private Int32 _maxValue;
        public PascalCase()
        {
        }

        public String GetSomething(Double value) {
            return value.ToString();
        }
    }
2.0. Utilização Proibida
Não utilize Notação Húngara em qualquer tipo de identificação, com exceção de Interfaces.

    🤢🤢
    public class PascalCase
    {
        private int _iValue;<-------
        public PascalCase()
        {
        }

        public string GetSomething(string strName <-----) {
            return strName<-----;
        }
    }

Não utilize UpperCase (screaming caps) na nomeação de objetos, inclusive para constants e variáveis readonly.

    🤢
    public class PASCALCASE
    {
        private const string NAMEIMPORTACAO;
        private readonly int? NULL;
    }
Não utilize Abreviações a menos que seja necessário para inferir significado ao código ou seja um termo muito utilizado em TI.

    😊
    public class PascalCase
    {
        private string _url;
        public PascalCase()
        {
            var uri = new Uri(_url);
        }
    }
    🤢
    public class PascalCase
    {
        private string _kbordaXpto;
        public PascalCase()
        {
            var nhtu = "";
        }
    }

Não utilize Undescores/Hífen em identificadores, com exceção para variáveis membro de classe, que utiliza undescore.

    😊
    public class PascalCase
    {
        private string _name;
    }
    🤢
    public class PascalCase
    {
        private string Access_Key;
        private string Form-Url;
    }