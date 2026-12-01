using System;
using System.Text;

class Program
{
    static void Main()
    {
        int n = int.Parse(Console.ReadLine() ?? "0");
        string[] parts = (Console.ReadLine() ?? "").Split(' ', StringSplitOptions.RemoveEmptyEntries);
        int[] a = new int[n];
        for (int i = 0; i < n; i++)
            a[i] = int.Parse(parts[i]);

        int[] answer = new int[n];
        // стек индексов; значения в нём убывают сверху вниз... наоборот:
        // сверху лежат элементы с МЕНЬШИМИ значениями
        int[] stack = new int[n];
        int top = -1; // указатель вершины

        for (int i = n - 1; i >= 0; i--)
        {
            // выкидываем элементы, которые не "строго меньше" a[i]
            while (top >= 0 && a[stack[top]] >= a[i])
                top--;

            answer[i] = top >= 0 ? stack[top] : -1;

            // текущий элемент становится кандидатом для элементов левее
            stack[++top] = i;
        }

        var sb = new StringBuilder();
        for (int i = 0; i < n; i++)
        {
            if (i > 0) sb.Append(' ');
            sb.Append(answer[i]);
        }
        Console.WriteLine(sb.ToString());
    }
}
