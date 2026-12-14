# Proyecto-Cajero-de-Banco
Proyecto 1 POO

## Apartado Dinero.cs
```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace Proyecto_Final
{
    
    public class Global
    {
        static public double Saldo = 5000;
    }
}
```

## Apartado Acceso.cs
```csharp
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Diagnostics.Eventing.Reader;
using System.Drawing;
using System.Linq;
using System.Security.Cryptography;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;

namespace Proyecto_Final
{
    public partial class Acceso : Form
    {
        public Acceso()
        {
            InitializeComponent();
        }

        int intentos = 3;

        private void btnAcceder_Click(object sender, EventArgs e)
        {
            string VariableEnviar = "Bienvenido(a) Aarón elige una operacion";
            double numCuenta = 286189;
            double contraseña = 1460;
            double numCuentaIngreso = Convert.ToDouble(txtNumCuenta.Text);
            double contraseñaIngreso = Convert.ToDouble(txtContraseña.Text);

           
               if (numCuenta == numCuentaIngreso && contraseña == contraseñaIngreso)
               {
                    this.Hide();
                    Menu frm = new Menu();
                    frm.txtBienvenida.Text = VariableEnviar;
                    frm.Show();
               }
               else
               {
                intentos--;
                MessageBox.Show("Contraseña incorrecta y/o Número de cuenta incorrecto, intentelo nuevamente","Error", MessageBoxButtons.OK, MessageBoxIcon.Exclamation);
                if (intentos==0)
                {
                    MessageBox.Show("Su cuenta ha sido bloqueada", "Advertencia", MessageBoxButtons.OK, MessageBoxIcon.Exclamation);
                    txtContraseña.Enabled = false;
                    txtNumCuenta.Enabled = false;
                    btnAcceder.Enabled = false;
                }
               }

        }

        private void btnSalir_Click(object sender, EventArgs e)
        {
            Application.Exit();
        }
    }
}
```

## Apartado Menu.cs
```csharp
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;

namespace Proyecto_Final
{
    public partial class Menu : Form
    {
        public Menu()
        {
            InitializeComponent();
        }

  
        string VariableSaldo = "Aarón tu saldo actual es de:";
        private void btnSaldo_Click(object sender, EventArgs e)
        {

            ConsultarSaldo frm = new ConsultarSaldo();

            frm.txtSaldo.Text = VariableSaldo;
            frm.txtTotal.Text = "$" + Global.Saldo.ToString(); 
            frm.Show();
            
        }

        private void btnPago_Click(object sender, EventArgs e)
        {
            
            RealizarPago frm = new RealizarPago();
            frm.txtSaldo.Text = VariableSaldo;
            
            frm.txtEfectivo.Text = "$" + Global.Saldo.ToString();
            frm.Show();
        }

        private void btnDepositos_Click(object sender, EventArgs e)
        {
            Deposito frm = new Deposito();
            frm.txtSaldo.Text = VariableSaldo;
            frm.txtEfectivo.Text = "$" + Global.Saldo.ToString();
            frm.Show();
        }

        private void btnRetiro_Click(object sender, EventArgs e)
        {
           
            Retiro frm = new Retiro();
            frm.txtEfectivo.Text = "$" + Global.Saldo.ToString();
            frm.Show();
        }

        private void btnSalír_Click(object sender, EventArgs e)
        {
            MessageBox.Show("Hasta Luego,¡Nos vemos pronto!", "Banamex" ,MessageBoxButtons.OK, MessageBoxIcon.Asterisk);
            Application.Exit();
        }

        private void button1_Click(object sender, EventArgs e)
        {
            MessageBox.Show("Programa Realizado por Aarón Razo Vargas, Mauricio Delgado Guerrero y Gustavo Antonio Herrera Ramirez", "Acerca De", MessageBoxButtons.OK, MessageBoxIcon.Information);
        }
    }
}
```

## Apartado ConsultarSaldo.cs
```csharp
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Security.Cryptography;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;

namespace Proyecto_Final
{
    public partial class ConsultarSaldo : Form
    {
        public ConsultarSaldo()
        {
            InitializeComponent();
        }

        private void btnRegresar_Click(object sender, EventArgs e)
        {
            this.Close();
        }

    
       
    }
}
```

## Apartado RealizarPago.cs
```csharp
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Runtime.InteropServices;
using System.Security.Cryptography;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;

namespace Proyecto_Final
{
    public partial class RealizarPago : Form
    {
        public RealizarPago()
        {
            InitializeComponent();
        }

        private void btnRegresar_Click(object sender, EventArgs e)
        {
            this.Close();
        }

        private void btnPagar_Click(object sender, EventArgs e)
        {
            double pago = Convert.ToDouble(txtPago.Text);          
            double efectivo = Global.Saldo - pago;
            if (pago > efectivo)
            {
                MessageBox.Show("Saldo Insuficiente", "Advertencia", MessageBoxButtons.OK, MessageBoxIcon.Exclamation);
            }
            else
            {
                txtEfectivo.Text = Convert.ToString("$" + efectivo);
            }
            
        }
    }
}
```

## Apartado Deposito.cs
```csharp
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;
using static System.Windows.Forms.VisualStyles.VisualStyleElement;

namespace Proyecto_Final
{
    public partial class Deposito : Form
    {
        public Deposito()
        {
            InitializeComponent();
        }

        private void btnRegresar_Click(object sender, EventArgs e)
        {
            this.Close();
        }

        private void btnCFE_Click(object sender, EventArgs e)
        {
            double pago = 400;
            double efectivo = Global.Saldo - pago;
            if (pago > efectivo)
            {
                MessageBox.Show("Saldo Insuficiente", "Advertencia", MessageBoxButtons.OK, MessageBoxIcon.Exclamation);
            }
            else
            {
                txtEfectivo.Text = Convert.ToString("$" + efectivo);
            }
        }

        private void btnTelmex_Click(object sender, EventArgs e)
        {
            double pago = 800;
            double efectivo = Global.Saldo - pago;
            if (pago > efectivo)
            {
                MessageBox.Show("Saldo Insuficiente", "Advertencia", MessageBoxButtons.OK, MessageBoxIcon.Exclamation);
            }
            else
            {
                txtEfectivo.Text = Convert.ToString("$" + efectivo);
            }
        }

        private void btnJapami_Click(object sender, EventArgs e)
        {
            double pago = 350;
            double efectivo = Global.Saldo - pago;
            if (pago > efectivo)
            {
                MessageBox.Show("Saldo Insuficiente", "Advertencia", MessageBoxButtons.OK, MessageBoxIcon.Exclamation);
            }
            else
            {
                txtEfectivo.Text = Convert.ToString("$" + efectivo);
            }
        }

        private void btnInfonavit_Click(object sender, EventArgs e)
        {
            double pago = 3000;
            double efectivo = Global.Saldo - pago;
            
            if (pago > 5000)
            {
                MessageBox.Show("Saldo Insuficiente", "Advertencia", MessageBoxButtons.OK, MessageBoxIcon.Exclamation);
            }
            else
            {
                txtEfectivo.Text = Convert.ToString("$" + efectivo);
            }
        }
    }
}
```

## Apartado Retiro.cs
```csharp
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;

namespace Proyecto_Final
{
    public partial class Retiro : Form
    {
        internal object txtRetiro;

        public Retiro()
        {
            InitializeComponent();
        }

        private void btnRegresar_Click(object sender, EventArgs e)
        {
            this.Close();
        }

        private void btnPago_Click(object sender, EventArgs e)
        {
          
            if (!double.TryParse(txtPago.Text, out double cantidad))
            {
                MessageBox.Show("Por favor, ingrese una cantidad válida.", "Error", MessageBoxButtons.OK, MessageBoxIcon.Error);
                return;
            }

            
            Billete[] billetes =
            {
                new Billete(1000, "mil"),
                new Billete(500, "quinientos"),
                new Billete(200, "doscientos"),
                new Billete(100, "cien"),
                new Billete(50, "cincuenta"),
                new Billete(20, "veinte")
            };

            Moneda[] monedas =
            {
                new Moneda(10, "diez"),
                new Moneda(5, "cinco"),
                new Moneda(2, "dos"),
                new Moneda(1, "un"),
                new Moneda(0.5, "cincuenta centavos"),
                new Moneda(0.01, "un centavo")
            };

            string resultado = "Descomposición de $" + cantidad + " en billetes y monedas:\r\n";

            foreach (var billete in billetes)
            {
                int cantidadBilletes = (int)(cantidad / billete.Valor);
                if (cantidadBilletes > 0)
                {
                    resultado += cantidadBilletes + " billete(s) de $" + billete.Valor + " (" + billete.Nombre + ")\r\n";
                    cantidad -= cantidadBilletes * billete.Valor;
                }
            }

            foreach (var moneda in monedas)
            {
                int cantidadMonedas = (int)(cantidad / moneda.Valor);
                if (cantidadMonedas > 0)
                {
                    resultado += cantidadMonedas + " moneda(s) de $" + moneda.Valor + " (" + moneda.Nombre + ")\r\n";
                    cantidad -= cantidadMonedas * moneda.Valor;
                }
            }
            txtEfectivo.Text = resultado;
        }
    }

    public class Billete
    {
        public int Valor { get; }
        public string Nombre { get; }

        public Billete(int valor, string nombre)
        {
            Valor = valor;
            Nombre = nombre;
        }
    }

    public class Moneda
    {
        public double Valor { get; }
        public string Nombre { get; }

        public Moneda(double valor, string nombre)
        {
            Valor = valor;
            Nombre = nombre;

        }
    }
}
```
