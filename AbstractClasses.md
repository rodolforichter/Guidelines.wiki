# Abstract Classes

Abstract Classes deverão ser escritas utilizando Pascal Case, prefixadas com Base. O .NET até o momento não proíbe, mas o design correto é que o construtor de classes abstract seja padronizado como protected.

**Padrão**: [Base]ObjectName

**Exemplo:** BaseFeeCalculation

    public abstract class BaseFeeCalculation
    {
        protected BaseFeeCalculation()
        {
        }
    }