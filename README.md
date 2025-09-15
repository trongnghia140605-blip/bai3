# bai3
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;

namespace WindowsFormsApp8
{
    public partial class Form1 : Form
    {
        public Form1()
        {
            InitializeComponent();
        }

        private void btnXuat_Click(object sender, EventArgs e)
        {
            string hoten = txtHoten.Text;
            string ngaysinh = dtNgaySinh.Value.ToString();
            string gioitinh = radNam.Checked ? "Nam" : "Nữ";

            string sothich = "";
            if (chkTheThao.Checked) sothich += "Thể thao, ";
            if (chkPhimAnh.Checked) sothich += "Phim ảnh, ";
            if (chkDuLich.Checked) sothich += "Du lịch, ";

            if (sothich.EndsWith(", "))
                sothich = sothich.Substring(0, sothich.Length - 2);

            string thongtin = $"Họ tên: {hoten}, Giới tính: {gioitinh}, " +
                              $"Ngày sinh: {ngaysinh}, Sở thích: {sothich}";

            MessageBox.Show(thongtin, "Thông tin người dùng");
        }
    }
}
