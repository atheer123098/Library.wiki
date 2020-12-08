1-### Login
package libary;

import java.sql.Statement;
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.ResultSet;
import java.sql.SQLException;
import static java.time.Clock.system;
import java.util.logging.Level;
import java.util.logging.Logger;
import javax.swing.JOptionPane;

public class Login extends javax.swing.JFrame {

    Connection connection = null;
    Statement statement = null;
    ResultSet resultSet = null;
    String query;
    static int x = 0;
    int curRow = 0;

    public Login()
    {
        initComponents();

    }
    @SuppressWarnings("unchecked")
    public void doConnect() {
        try {
            String URL = "jdbc:mysql://localhost/libary?autoReconnect=true&useSSL=false";
            String username = "root";
            String password = "1234";
            connection = DriverManager.getConnection(URL, username, password);
            statement = connection.createStatement();
            System.out.println("here");
        } catch (SQLException ex) {
        }
    }
    @SuppressWarnings("unchecked")
    // <editor-fold defaultstate="collapsed" desc="Generated Code">                          
    private void initComponents() {

        jLabel1 = new javax.swing.JLabel();
        jLabel2 = new javax.swing.JLabel();
        password = new javax.swing.JTextField();
        username = new javax.swing.JTextField();
        jPanel1 = new javax.swing.JPanel();
        login = new javax.swing.JButton();
        login1 = new javax.swing.JButton();

        setDefaultCloseOperation(javax.swing.WindowConstants.EXIT_ON_CLOSE);
        setBackground(new java.awt.Color(51, 153, 255));
        setCursor(new java.awt.Cursor(java.awt.Cursor.DEFAULT_CURSOR));
        setForeground(new java.awt.Color(51, 153, 255));
        setIconImages(null);
        setResizable(false);
        getContentPane().setLayout(null);

        jLabel1.setFont(new java.awt.Font("Tahoma", 1, 14)); // NOI18N
        jLabel1.setForeground(new java.awt.Color(204, 255, 204));
        jLabel1.setText("User Name");
        getContentPane().add(jLabel1);
        jLabel1.setBounds(30, 50, 90, 20);

        jLabel2.setBackground(new java.awt.Color(204, 255, 204));
        jLabel2.setFont(new java.awt.Font("Tahoma", 1, 14)); // NOI18N
        jLabel2.setForeground(new java.awt.Color(204, 255, 204));
        jLabel2.setText("Password");
        getContentPane().add(jLabel2);
        jLabel2.setBounds(30, 120, 100, 17);

        password.setToolTipText("enter password");
        getContentPane().add(password);
        password.setBounds(130, 110, 130, 30);

        username.setToolTipText("enter user name");
        getContentPane().add(username);
        username.setBounds(130, 50, 130, 30);

        jPanel1.setBackground(new java.awt.Color(0, 102, 102));
        jPanel1.setBorder(javax.swing.BorderFactory.createLineBorder(new java.awt.Color(0, 0, 153), 2));
        jPanel1.setForeground(new java.awt.Color(0, 102, 102));
        jPanel1.setToolTipText("");
        jPanel1.setLayout(null);

        login.setBackground(new java.awt.Color(0, 204, 204));
        login.setFont(new java.awt.Font("Tahoma", 1, 14)); // NOI18N
        login.setForeground(new java.awt.Color(102, 0, 0));
        login.setText("Login");
        login.addActionListener(new java.awt.event.ActionListener() {
            public void actionPerformed(java.awt.event.ActionEvent evt) {
                loginActionPerformed(evt);
            }
        });
        jPanel1.add(login);
        login.setBounds(50, 210, 110, 40);

        login1.setBackground(new java.awt.Color(0, 204, 204));
        login1.setFont(new java.awt.Font("Tahoma", 1, 14)); // NOI18N
        login1.setForeground(new java.awt.Color(102, 0, 0));
        login1.setText("Cancel");
        login1.addActionListener(new java.awt.event.ActionListener() {
            public void actionPerformed(java.awt.event.ActionEvent evt) {
                login1ActionPerformed(evt);
            }
        });
        jPanel1.add(login1);
        login1.setBounds(190, 210, 110, 40);

        getContentPane().add(jPanel1);
        jPanel1.setBounds(0, 0, 390, 270);

        getAccessibleContext().setAccessibleDescription("");

        setSize(new java.awt.Dimension(406, 309));
        setLocationRelativeTo(null);
    }// </editor-fold>                        

    private void loginActionPerformed(java.awt.event.ActionEvent evt) {                                      

        doConnect();
        query = "select * from user where username = " + Integer.parseInt(username.getText()) + " and password = '" + password.getText() + "';";
        try {
            resultSet = statement.executeQuery(query);
        } catch (SQLException ex) {
            Logger.getLogger(Login.class.getName()).log(Level.SEVERE, null, ex);
        }
        try {
            if (resultSet.next() == true) {
                {
                    new Login().setVisible(false);
                    new splashDemo().main(null);

                }
            } else {
                JOptionPane.showMessageDialog(this, "User name or password error");

            }
        } catch (SQLException ex) {
            Logger.getLogger(Login.class.getName()).log(Level.SEVERE, null, ex);
        }
    }                                     

    private void login1ActionPerformed(java.awt.event.ActionEvent evt) {                                       

        System.exit(0);
    }                                      

    /**
     * @param args the command line arguments
     */
    public static void main(String args[]) throws SQLException {
        /* Set the Nimbus look and feel */
        //<editor-fold defaultstate="collapsed" desc=" Look and feel setting code (optional) ">
        /* If Nimbus (introduced in Java SE 6) is not available, stay with the default look and feel.
         * For details see http://download.oracle.com/javase/tutorial/uiswing/lookandfeel/plaf.html 
         */
        try {
            for (javax.swing.UIManager.LookAndFeelInfo info : javax.swing.UIManager.getInstalledLookAndFeels()) {
                if ("Nimbus".equals(info.getName())) {
                    javax.swing.UIManager.setLookAndFeel(info.getClassName());
                    break;
                }
            }
        } catch (ClassNotFoundException ex) {
            java.util.logging.Logger.getLogger(Login.class.getName()).log(java.util.logging.Level.SEVERE, null, ex);
        } catch (InstantiationException ex) {
            java.util.logging.Logger.getLogger(Login.class.getName()).log(java.util.logging.Level.SEVERE, null, ex);
        } catch (IllegalAccessException ex) {
            java.util.logging.Logger.getLogger(Login.class.getName()).log(java.util.logging.Level.SEVERE, null, ex);
        } catch (javax.swing.UnsupportedLookAndFeelException ex) {
            java.util.logging.Logger.getLogger(Login.class.getName()).log(java.util.logging.Level.SEVERE, null, ex);
        }
        //</editor-fold>

        /* Create and display the form */
        java.awt.EventQueue.invokeLater(new Runnable() {
            public void run() {
                new Login().setVisible(true);
            }
        });
    }
## 2-Statisticsf
package libary;

import java.awt.ComponentOrientation;
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.sql.Statement;
import java.text.DateFormat;
import java.text.ParseException;
import java.text.SimpleDateFormat;
import java.util.Date;
import java.util.Locale;
import java.util.logging.Level;
import java.util.logging.Logger;
import javax.swing.DefaultListModel;
import javax.swing.JList;
import javax.swing.JOptionPane;

 
public class Statisticsf extends javax.swing.JFrame {

    Connection connection = null;
    Statement statement = null;
    ResultSet resultSet = null;
    String query;
    int curRow = 0;
    int x;

    public Statisticsf() {
        initComponents();
    }
    @SuppressWarnings("unchecked")
    // <editor-fold defaultstate="collapsed" desc="Generated Code">                          
    private void initComponents() {

        jPasswordField1 = new javax.swing.JPasswordField();
        jPanel2 = new javax.swing.JPanel();
        jPanel1 = new javax.swing.JPanel();
        btnback = new javax.swing.JButton();
        btnregister1 = new javax.swing.JButton();
        btnregister2 = new javax.swing.JButton();
        btnregister3 = new javax.swing.JButton();
        jSeparator1 = new javax.swing.JSeparator();
        jt = new javax.swing.JScrollPane();
        jList1 = new javax.swing.JList<>();

        jPasswordField1.setText("jPasswordField1");

        setDefaultCloseOperation(javax.swing.WindowConstants.EXIT_ON_CLOSE);
        getContentPane().setLayout(null);

        jPanel2.setBackground(new java.awt.Color(0, 102, 102));
        jPanel2.setLayout(null);

        jPanel1.setBackground(new java.awt.Color(204, 255, 204));
        jPanel1.setBorder(javax.swing.BorderFactory.createTitledBorder(javax.swing.BorderFactory.createLineBorder(new java.awt.Color(102, 255, 51)), "Statistics", javax.swing.border.TitledBorder.DEFAULT_JUSTIFICATION, javax.swing.border.TitledBorder.DEFAULT_POSITION, new java.awt.Font("Tahoma", 1, 24), new java.awt.Color(204, 51, 0))); // NOI18N
        jPanel1.setLayout(null);

        btnback.setFont(new java.awt.Font("Tahoma", 1, 14)); // NOI18N
        btnback.setForeground(new java.awt.Color(153, 0, 0));
        btnback.setText("Back");
        btnback.addActionListener(new java.awt.event.ActionListener() {
            public void actionPerformed(java.awt.event.ActionEvent evt) {
                btnbackActionPerformed(evt);
            }
        });
        jPanel1.add(btnback);
        btnback.setBounds(560, 150, 90, 30);

        btnregister1.setFont(new java.awt.Font("Tahoma", 1, 14)); // NOI18N
        btnregister1.setForeground(new java.awt.Color(0, 0, 153));
        btnregister1.setText("List of Borrower");
        btnregister1.addActionListener(new java.awt.event.ActionListener() {
            public void actionPerformed(java.awt.event.ActionEvent evt) {
                btnregister1ActionPerformed(evt);
            }
        });
        jPanel1.add(btnregister1);
        btnregister1.setBounds(30, 50, 220, 60);

        btnregister2.setFont(new java.awt.Font("Tahoma", 1, 14)); // NOI18N
        btnregister2.setForeground(new java.awt.Color(0, 0, 153));
        btnregister2.setText("Late Borrower ");
        btnregister2.addActionListener(new java.awt.event.ActionListener() {
            public void actionPerformed(java.awt.event.ActionEvent evt) {
                btnregister2ActionPerformed(evt);
            }
        });
        jPanel1.add(btnregister2);
        btnregister2.setBounds(270, 100, 220, 50);

        btnregister3.setFont(new java.awt.Font("Tahoma", 1, 14)); // NOI18N
        btnregister3.setForeground(new java.awt.Color(0, 0, 153));
        btnregister3.setText("List of Books");
        btnregister3.addActionListener(new java.awt.event.ActionListener() {
            public void actionPerformed(java.awt.event.ActionEvent evt) {
                btnregister3ActionPerformed(evt);
            }
        });
        jPanel1.add(btnregister3);
        btnregister3.setBounds(30, 130, 220, 50);
        jPanel1.add(jSeparator1);
        jSeparator1.setBounds(10, 190, 650, 10);

        jt.setViewportBorder(new javax.swing.border.LineBorder(new java.awt.Color(0, 102, 102), 2, true));

        jt.setViewportView(jList1);

        jPanel1.add(jt);
        jt.setBounds(10, 200, 640, 210);

        jPanel2.add(jPanel1);
        jPanel1.setBounds(10, 10, 670, 430);

        getContentPane().add(jPanel2);
        jPanel2.setBounds(0, 0, 690, 460);

        setSize(new java.awt.Dimension(706, 501));
        setLocationRelativeTo(null);
    }// </editor-fold>                        
 public void doConnect() {
        try {
            String URL = "jdbc:mysql://localhost/libary?autoReconnect=true&useSSL=false";
            String username = "root";
            String password = "1234";
            connection = DriverManager.getConnection(URL, username, password);
            statement = connection.createStatement();
            System.out.println("here");
        } catch (SQLException ex) {
        }
    }
    private void btnbackActionPerformed(java.awt.event.ActionEvent evt) {                                        
        new Statisticsf().setVisible(false);
        new mainInterface().setVisible(true);
    }                                       

    private void btnregister1ActionPerformed(java.awt.event.ActionEvent evt) {                                             
        // list of borrower
        DefaultListModel dt = new DefaultListModel();
        dt.addElement("ID , fname ,lname ,address , mobie ,email");
        try {
            doConnect();
            String d = "SELECT * FROM borrower ";

            try {
                resultSet = statement.executeQuery(d);

            } catch (SQLException ex) {
                Logger.getLogger(BorrowOp.class.getName()).log(Level.SEVERE, null, ex);
            }
            if (resultSet.next()) {
                while (resultSet.next()) {
                    dt.addElement(resultSet.getString("ID") + " , " + resultSet.getString("fname") + " , " + resultSet.getString("lname") + " , " + resultSet.getString("address") + " , " + resultSet.getString("mobie") + " , " + resultSet.getString("email"));
                }
                jList1.setModel(dt);
            } else {
                JOptionPane.showMessageDialog(this, "there is no book");
            }
        } catch (SQLException ex) {
            Logger.getLogger(BorrowOp.class.getName()).log(Level.SEVERE, null, ex);
        }


    }                                            

    private void btnregister2ActionPerformed(java.awt.event.ActionEvent evt) {                                             
        //late borrower
        DateFormat dateFormat = new SimpleDateFormat("yyyy-MM-dd");
        Date date = new Date();

        DefaultListModel dt = new DefaultListModel();
        dt.addElement("id , Borrwer id , book id , borrow date ,return date");
        try {
            doConnect();
            String d = "SELECT * FROM borrowbook where status = 0 and  enddate < " + dateFormat.format(date);

            try {
                resultSet = statement.executeQuery(d);

            } catch (SQLException ex) {
                Logger.getLogger(BorrowOp.class.getName()).log(Level.SEVERE, null, ex);
            }
            if (resultSet.next()) {
                while (resultSet.next()) {
                    dt.addElement(resultSet.getString("id") + " , " + resultSet.getString("BorrowerId") + " , " + resultSet.getString("bookid") + " , " + resultSet.getString("bdate") + " , " + resultSet.getString("enddate"));
                }
                jList1.setModel(dt);
            } else {
                JOptionPane.showMessageDialog(this, "there is no late books");
            }
        } catch (SQLException ex) {
            Logger.getLogger(BorrowOp.class.getName()).log(Level.SEVERE, null, ex);
        }

    }                                            

    private void btnregister3ActionPerformed(java.awt.event.ActionEvent evt) {                                             
        // list of book
        DefaultListModel dt = new DefaultListModel();
        dt.addElement("id , book name , auther id , eddition ,book description");
        try {
            doConnect();
            String d = "SELECT * FROM book ";

            try {
                resultSet = statement.executeQuery(d);

            } catch (SQLException ex) {
                Logger.getLogger(BorrowOp.class.getName()).log(Level.SEVERE, null, ex);
            }
            if (resultSet.next()) {
                while (resultSet.next()) {
                    dt.addElement(resultSet.getString("bookid") + " , " + resultSet.getString("BookName") + " , " + resultSet.getString("autherid") + " , " + resultSet.getString("eddition") + " , " + resultSet.getString("bookdescription"));
                }
                jList1.setModel(dt);
            } else {
                JOptionPane.showMessageDialog(this, "there is no book");
            }
        } catch (SQLException ex) {
            Logger.getLogger(BorrowOp.class.getName()).log(Level.SEVERE, null, ex);
        }

    }                                            

    /**
     * @param args the command line arguments
     */
    public static void main(String args[]) {
        /* Set the Nimbus look and feel */
        //<editor-fold defaultstate="collapsed" desc=" Look and feel setting code (optional) ">
        /* If Nimbus (introduced in Java SE 6) is not available, stay with the default look and feel.
         * For details see http://download.oracle.com/javase/tutorial/uiswing/lookandfeel/plaf.html 
         */
        try {
            for (javax.swing.UIManager.LookAndFeelInfo info : javax.swing.UIManager.getInstalledLookAndFeels()) {
                if ("Nimbus".equals(info.getName())) {
                    javax.swing.UIManager.setLookAndFeel(info.getClassName());
                    break;
                }
            }
        } catch (ClassNotFoundException ex) {
            java.util.logging.Logger.getLogger(Statisticsf.class.getName()).log(java.util.logging.Level.SEVERE, null, ex);
        } catch (InstantiationException ex) {
            java.util.logging.Logger.getLogger(Statisticsf.class.getName()).log(java.util.logging.Level.SEVERE, null, ex);
        } catch (IllegalAccessException ex) {
            java.util.logging.Logger.getLogger(Statisticsf.class.getName()).log(java.util.logging.Level.SEVERE, null, ex);
        } catch (javax.swing.UnsupportedLookAndFeelException ex) {
            java.util.logging.Logger.getLogger(Statisticsf.class.getName()).log(java.util.logging.Level.SEVERE, null, ex);
        }
        //</editor-fold>

        /* Create and display the form */
        java.awt.EventQueue.invokeLater(new Runnable() {
            public void run() {
                new Statisticsf().setVisible(true);
            }
        });
    }
### 3-BorrowOp
/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */
package libary;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.sql.Statement;
import java.text.DateFormat;
import java.text.SimpleDateFormat;
import java.time.LocalDate;
import java.util.logging.Level;
import java.util.logging.Logger;
import javax.swing.JOptionPane;


public class returnBook extends javax.swing.JFrame {

  DateFormat dateFormat = new SimpleDateFormat("yyyy-MM-dd");
    Connection connection = null;
    Statement statement = null;
    ResultSet resultSet = null;
    int ser=0;
    String query;
    int curRow = 0;
    public returnBook() {
        initComponents();
    }

    /**
     * This method is called from within the constructor to initialize the form.
     * WARNING: Do NOT modify this code. The content of this method is always
     * regenerated by the Form Editor.
     */
    @SuppressWarnings("unchecked")
    // <editor-fold defaultstate="collapsed" desc="Generated Code">                          
    private void initComponents() {

        jPanel1 = new javax.swing.JPanel();
        jLabel1 = new javax.swing.JLabel();
        t1 = new javax.swing.JTextField();
        btnregister = new javax.swing.JButton();
        btnback = new javax.swing.JButton();
        t6 = new javax.swing.JTextField();
        jLabel2 = new javax.swing.JLabel();
        jLabel5 = new javax.swing.JLabel();
        jLabel8 = new javax.swing.JLabel();
        t5 = new javax.swing.JTextField();
        t2 = new javax.swing.JTextField();
        jPanel2 = new javax.swing.JPanel();

        setDefaultCloseOperation(javax.swing.WindowConstants.EXIT_ON_CLOSE);
        getContentPane().setLayout(null);

        jPanel1.setBackground(new java.awt.Color(204, 255, 204));
        jPanel1.setBorder(javax.swing.BorderFactory.createTitledBorder(javax.swing.BorderFactory.createLineBorder(new java.awt.Color(102, 255, 51)), "Return Book", javax.swing.border.TitledBorder.DEFAULT_JUSTIFICATION, javax.swing.border.TitledBorder.DEFAULT_POSITION, new java.awt.Font("Tahoma", 1, 24), new java.awt.Color(204, 51, 0))); // NOI18N
        jPanel1.setLayout(null);

        jLabel1.setFont(new java.awt.Font("Tahoma", 1, 12)); // NOI18N
        jLabel1.setText("Book  ID");
        jPanel1.add(jLabel1);
        jLabel1.setBounds(90, 50, 90, 15);

        t1.addMouseListener(new java.awt.event.MouseAdapter() {
            public void mouseExited(java.awt.event.MouseEvent evt) {
                t1MouseExited(evt);
            }
        });
        jPanel1.add(t1);
        t1.setBounds(220, 50, 180, 20);

        btnregister.setFont(new java.awt.Font("Tahoma", 1, 14)); // NOI18N
        btnregister.setForeground(new java.awt.Color(0, 0, 153));
        btnregister.setText("Return");
        btnregister.addActionListener(new java.awt.event.ActionListener() {
            public void actionPerformed(java.awt.event.ActionEvent evt) {
                btnregisterActionPerformed(evt);
            }
        });
        jPanel1.add(btnregister);
        btnregister.setBounds(110, 220, 80, 30);

        btnback.setFont(new java.awt.Font("Tahoma", 1, 14)); // NOI18N
        btnback.setForeground(new java.awt.Color(153, 0, 0));
        btnback.setText("Back");
        btnback.addActionListener(new java.awt.event.ActionListener() {
            public void actionPerformed(java.awt.event.ActionEvent evt) {
                btnbackActionPerformed(evt);
            }
        });
        jPanel1.add(btnback);
        btnback.setBounds(250, 220, 70, 30);
        jPanel1.add(t6);
        t6.setBounds(220, 160, 180, 20);

        jLabel2.setFont(new java.awt.Font("Tahoma", 1, 12)); // NOI18N
        jLabel2.setText("Borrower ID");
        jPanel1.add(jLabel2);
        jLabel2.setBounds(90, 80, 80, 15);

        jLabel5.setFont(new java.awt.Font("Tahoma", 1, 12)); // NOI18N
        jLabel5.setText("Date of Return");
        jPanel1.add(jLabel5);
        jLabel5.setBounds(80, 160, 100, 15);

        jLabel8.setFont(new java.awt.Font("Tahoma", 1, 12)); // NOI18N
        jLabel8.setText("Date of Borrow");
        jPanel1.add(jLabel8);
        jLabel8.setBounds(80, 120, 95, 15);

        t5.setEditable(false);
        jPanel1.add(t5);
        t5.setBounds(220, 120, 180, 20);

        t2.setEditable(false);
        jPanel1.add(t2);
        t2.setBounds(219, 80, 180, 20);

        getContentPane().add(jPanel1);
        jPanel1.setBounds(39, 30, 420, 290);

        jPanel2.setBackground(new java.awt.Color(0, 102, 102));
        jPanel2.setLayout(null);
        getContentPane().add(jPanel2);
        jPanel2.setBounds(0, 0, 500, 360);

        setSize(new java.awt.Dimension(516, 399));
        setLocationRelativeTo(null);
    }// </editor-fold>                        
public void doConnect( ) 
    {
        try 
        {
            String URL = "jdbc:mysql://localhost/libary?autoReconnect=true&useSSL=false";
            String username = "root";
            String password = "1234";
  connection = DriverManager.getConnection(URL, username, password);
            statement =   connection.createStatement();
  System.out.println("here");
        } catch (SQLException ex) 
        {     
        }
    } 
    private void btnregisterActionPerformed(java.awt.event.ActionEvent evt) {                                            
      try {
          doConnect();
           LocalDate date1 = LocalDate.parse(t6.getText());
          String d="update borrowbook set status = 1 and enddate = '" + date1 +"' where id = " + ser ;
          
          
          
          int r=statement.executeUpdate(d);
          
          if (r==1){
              JOptionPane.showMessageDialog(this,"the book return sucssefully");   
          }
          else {
              JOptionPane.showMessageDialog(this,"faild return book");         
          }
      } catch (SQLException ex) {
          Logger.getLogger(returnBook.class.getName()).log(Level.SEVERE, null, ex);
      }
        
    }                                           

    private void btnbackActionPerformed(java.awt.event.ActionEvent evt) {                                        
        new returnBook().setVisible(false);
        new mainInterface().setVisible(true);
    }                                       

    private void t1MouseExited(java.awt.event.MouseEvent evt) {                               
          doConnect();
                    String d="SELECT * FROM borrowbook where bookid = " +Integer.parseInt(t1.getText());
                   
                   
                   try {
                       //    query="INSERT INTO libary.book (bookid, `BookName`, bookdescription, `releaseDate`, autherid) \n" +
//"	VALUES (" +();

               resultSet=statement.executeQuery(d);
                   } catch (SQLException ex) {
                       Logger.getLogger(BorrowOp.class.getName()).log(Level.SEVERE, null, ex);
                   }
      try {
          if (resultSet.next() ) {
              
              ser=Integer.parseInt(resultSet.getString("id"));
              t2.setText(resultSet.getString("BorrowerId"));
             
              t5.setText(resultSet.getString("bdate"));
              t6.setText(resultSet.getString("enddate"));
              
              
              
          }
          else {
              JOptionPane.showMessageDialog(this,"there is no book");         
          }
      } catch (SQLException ex) {
          Logger.getLogger(returnBook.class.getName()).log(Level.SEVERE, null, ex);
      }
    }                              

    /**
     * @param args the command line arguments
     */
    public static void main(String args[]) {
        /* Set the Nimbus look and feel */
        //<editor-fold defaultstate="collapsed" desc=" Look and feel setting code (optional) ">
        /* If Nimbus (introduced in Java SE 6) is not available, stay with the default look and feel.
         * For details see http://download.oracle.com/javase/tutorial/uiswing/lookandfeel/plaf.html 
         */
        try {
            for (javax.swing.UIManager.LookAndFeelInfo info : javax.swing.UIManager.getInstalledLookAndFeels()) {
                if ("Nimbus".equals(info.getName())) {
                    javax.swing.UIManager.setLookAndFeel(info.getClassName());
                    break;
                }
            }
        } catch (ClassNotFoundException ex) {
            java.util.logging.Logger.getLogger(returnBook.class.getName()).log(java.util.logging.Level.SEVERE, null, ex);
        } catch (InstantiationException ex) {
            java.util.logging.Logger.getLogger(returnBook.class.getName()).log(java.util.logging.Level.SEVERE, null, ex);
        } catch (IllegalAccessException ex) {
            java.util.logging.Logger.getLogger(returnBook.class.getName()).log(java.util.logging.Level.SEVERE, null, ex);
        } catch (javax.swing.UnsupportedLookAndFeelException ex) {
            java.util.logging.Logger.getLogger(returnBook.class.getName()).log(java.util.logging.Level.SEVERE, null, ex);
        }
        //</editor-fold>

        /* Create and display the form */
        java.awt.EventQueue.invokeLater(new Runnable() {
            public void run() {
                new returnBook().setVisible(true);
            }
        });
    }
}
## 4-mainInterface
package libary;

import java.sql.SQLException;
import java.util.logging.Level;
import java.util.logging.Logger;

public class mainInterface extends javax.swing.JFrame {

    public mainInterface() {
        initComponents();

    }

    @SuppressWarnings("unchecked")
    // <editor-fold defaultstate="collapsed" desc="Generated Code">                          
    private void initComponents() {

        jPanel1 = new javax.swing.JPanel();
        btnstatistics = new javax.swing.JButton();
        btnnewstudent = new javax.swing.JButton();
        jLabel5 = new javax.swing.JLabel();
        jLabel7 = new javax.swing.JLabel();
        jLabel6 = new javax.swing.JLabel();
        btnnewbook = new javax.swing.JButton();
        jPanel2 = new javax.swing.JPanel();
        btnrbook = new javax.swing.JButton();
        jLabel8 = new javax.swing.JLabel();
        jLabel10 = new javax.swing.JLabel();
        btnibook = new javax.swing.JButton();
        btnibook1 = new javax.swing.JButton();
        jLabel9 = new javax.swing.JLabel();
        jPanel3 = new javax.swing.JPanel();
        btnrbook1 = new javax.swing.JButton();
        jLabel12 = new javax.swing.JLabel();
        btnibook2 = new javax.swing.JButton();
        jLabel13 = new javax.swing.JLabel();
        jMenuBar1 = new javax.swing.JMenuBar();
        jMenu1 = new javax.swing.JMenu();
        miexit = new javax.swing.JMenuItem();
        milogout = new javax.swing.JMenuItem();
        jMenu2 = new javax.swing.JMenu();
        miabout = new javax.swing.JMenuItem();

        setDefaultCloseOperation(javax.swing.WindowConstants.EXIT_ON_CLOSE);
        getContentPane().setLayout(null);

        jPanel1.setBorder(javax.swing.BorderFactory.createTitledBorder(javax.swing.BorderFactory.createLineBorder(new java.awt.Color(102, 255, 102)), "Operation", javax.swing.border.TitledBorder.DEFAULT_JUSTIFICATION, javax.swing.border.TitledBorder.DEFAULT_POSITION, new java.awt.Font("Tahoma", 1, 24), new java.awt.Color(0, 102, 204))); // NOI18N
        jPanel1.setLayout(null);

        btnstatistics.setIcon(new javax.swing.ImageIcon(getClass().getResource("/images/statistics.jpg"))); // NOI18N
        btnstatistics.addActionListener(new java.awt.event.ActionListener() {
            public void actionPerformed(java.awt.event.ActionEvent evt) {
                btnstatisticsActionPerformed(evt);
            }
        });
        jPanel1.add(btnstatistics);
        btnstatistics.setBounds(208, 42, 175, 130);

        btnnewstudent.setIcon(new javax.swing.ImageIcon(getClass().getResource("/images/add.png"))); // NOI18N
        btnnewstudent.addActionListener(new java.awt.event.ActionListener() {
            public void actionPerformed(java.awt.event.ActionEvent evt) {
                btnnewstudentActionPerformed(evt);
            }
        });
        jPanel1.add(btnnewstudent);
        btnnewstudent.setBounds(401, 42, 175, 130);

        jLabel5.setFont(new java.awt.Font("Tahoma", 1, 12)); // NOI18N
        jLabel5.setForeground(new java.awt.Color(0, 51, 153));
        jLabel5.setText("Add Book");
        jPanel1.add(jLabel5);
        jLabel5.setBounds(73, 190, 60, 15);

        jLabel7.setFont(new java.awt.Font("Tahoma", 1, 12)); // NOI18N
        jLabel7.setForeground(new java.awt.Color(0, 0, 153));
        jLabel7.setText("New Borrower");
        jPanel1.add(jLabel7);
        jLabel7.setBounds(434, 190, 87, 15);

        jLabel6.setFont(new java.awt.Font("Tahoma", 1, 12)); // NOI18N
        jLabel6.setForeground(new java.awt.Color(0, 0, 153));
        jLabel6.setText("Statistics");
        jPanel1.add(jLabel6);
        jLabel6.setBounds(292, 190, 57, 15);

        btnnewbook.setIcon(new javax.swing.ImageIcon(getClass().getResource("/images/download1234.jpg"))); // NOI18N
        btnnewbook.addActionListener(new java.awt.event.ActionListener() {
            public void actionPerformed(java.awt.event.ActionEvent evt) {
                btnnewbookActionPerformed(evt);
            }
        });
        jPanel1.add(btnnewbook);
        btnnewbook.setBounds(15, 42, 175, 130);

        getContentPane().add(jPanel1);
        jPanel1.setBounds(70, 60, 620, 210);

        jPanel2.setBorder(javax.swing.BorderFactory.createTitledBorder(javax.swing.BorderFactory.createLineBorder(new java.awt.Color(102, 255, 204)), "Action", javax.swing.border.TitledBorder.DEFAULT_JUSTIFICATION, javax.swing.border.TitledBorder.DEFAULT_POSITION, new java.awt.Font("Tahoma", 1, 24), new java.awt.Color(255, 102, 102))); // NOI18N
        jPanel2.setLayout(null);

        btnrbook.setIcon(new javax.swing.ImageIcon(getClass().getResource("/images/return.jpg"))); // NOI18N
        btnrbook.addActionListener(new java.awt.event.ActionListener() {
            public void actionPerformed(java.awt.event.ActionEvent evt) {
                btnrbookActionPerformed(evt);
            }
        });
        jPanel2.add(btnrbook);
        btnrbook.setBounds(388, 42, 175, 130);

        jLabel8.setFont(new java.awt.Font("Tahoma", 1, 12)); // NOI18N
        jLabel8.setForeground(new java.awt.Color(0, 0, 153));
        jLabel8.setText("Manage  Book");
        jPanel2.add(jLabel8);
        jLabel8.setBounds(204, 190, 87, 15);

        jLabel10.setFont(new java.awt.Font("Tahoma", 1, 12)); // NOI18N
        jLabel10.setForeground(new java.awt.Color(0, 0, 153));
        jLabel10.setText("Return Book");
        jPanel2.add(jLabel10);
        jLabel10.setBounds(433, 190, 78, 15);

        btnibook.setIcon(new javax.swing.ImageIcon(getClass().getResource("/images/borrow.png"))); // NOI18N
        btnibook.addActionListener(new java.awt.event.ActionListener() {
            public void actionPerformed(java.awt.event.ActionEvent evt) {
                btnibookActionPerformed(evt);
            }
        });
        jPanel2.add(btnibook);
        btnibook.setBounds(5, 42, 159, 130);

        btnibook1.setIcon(new javax.swing.ImageIcon(getClass().getResource("/images/book.png"))); // NOI18N
        btnibook1.addActionListener(new java.awt.event.ActionListener() {
            public void actionPerformed(java.awt.event.ActionEvent evt) {
                btnibook1ActionPerformed(evt);
            }
        });
        jPanel2.add(btnibook1);
        btnibook1.setBounds(195, 42, 175, 130);

        jLabel9.setFont(new java.awt.Font("Tahoma", 1, 12)); // NOI18N
        jLabel9.setForeground(new java.awt.Color(0, 0, 153));
        jLabel9.setText("Borrow  Book");
        jPanel2.add(jLabel9);
        jLabel9.setBounds(51, 191, 84, 14);

        getContentPane().add(jPanel2);
        jPanel2.setBounds(90, 270, 590, 0);

        jPanel3.setBorder(javax.swing.BorderFactory.createTitledBorder(javax.swing.BorderFactory.createLineBorder(new java.awt.Color(102, 255, 204)), "Action", javax.swing.border.TitledBorder.DEFAULT_JUSTIFICATION, javax.swing.border.TitledBorder.DEFAULT_POSITION, new java.awt.Font("Tahoma", 1, 24), new java.awt.Color(255, 102, 102))); // NOI18N
        jPanel3.setLayout(null);

        btnrbook1.setIcon(new javax.swing.ImageIcon(getClass().getResource("/images/return.jpg"))); // NOI18N
        btnrbook1.addActionListener(new java.awt.event.ActionListener() {
            public void actionPerformed(java.awt.event.ActionEvent evt) {
                btnrbook1ActionPerformed(evt);
            }
        });
        jPanel3.add(btnrbook1);
        btnrbook1.setBounds(340, 30, 190, 160);

        jLabel12.setFont(new java.awt.Font("Tahoma", 1, 12)); // NOI18N
        jLabel12.setForeground(new java.awt.Color(0, 0, 153));
        jLabel12.setText("Return Book");
        jPanel3.add(jLabel12);
        jLabel12.setBounds(390, 200, 78, 15);

        btnibook2.setIcon(new javax.swing.ImageIcon(getClass().getResource("/images/borrow.png"))); // NOI18N
        btnibook2.addActionListener(new java.awt.event.ActionListener() {
            public void actionPerformed(java.awt.event.ActionEvent evt) {
                btnibook2ActionPerformed(evt);
            }
        });
        jPanel3.add(btnibook2);
        btnibook2.setBounds(40, 40, 190, 150);

        jLabel13.setFont(new java.awt.Font("Tahoma", 1, 12)); // NOI18N
        jLabel13.setForeground(new java.awt.Color(0, 0, 153));
        jLabel13.setText("Borrow  Book");
        jPanel3.add(jLabel13);
        jLabel13.setBounds(90, 200, 84, 14);

        getContentPane().add(jPanel3);
        jPanel3.setBounds(70, 280, 620, 230);

        jMenu1.setText("File");

        miexit.setText("Exit");
        miexit.addActionListener(new java.awt.event.ActionListener() {
            public void actionPerformed(java.awt.event.ActionEvent evt) {
                miexitActionPerformed(evt);
            }
        });
        jMenu1.add(miexit);

        milogout.setText("Logout");
        milogout.addActionListener(new java.awt.event.ActionListener() {
            public void actionPerformed(java.awt.event.ActionEvent evt) {
                milogoutActionPerformed(evt);
            }
        });
        jMenu1.add(milogout);

        jMenuBar1.add(jMenu1);

        jMenu2.setText("Edit");

        miabout.setText("About");
        jMenu2.add(miabout);

        jMenuBar1.add(jMenu2);

        setJMenuBar(jMenuBar1);

        setSize(new java.awt.Dimension(798, 586));
        setLocationRelativeTo(null);
    }// </editor-fold>                        

    private void miexitActionPerformed(java.awt.event.ActionEvent evt) {                                       
        System.exit(0);
    }                                      

    private void milogoutActionPerformed(java.awt.event.ActionEvent evt) {                                         
        new Login().setVisible(true);
        this.setVisible(false);
    }                                        

    private void btnrbookActionPerformed(java.awt.event.ActionEvent evt) {                                         

    }                                        

    private void btnibook1ActionPerformed(java.awt.event.ActionEvent evt) {                                          
        // TODO add your handling code here:
    }                                         

    private void btnibookActionPerformed(java.awt.event.ActionEvent evt) {                                         
        try {
            new BorrowOp().setVisible(true);
        } catch (SQLException ex) {
            Logger.getLogger(mainInterface.class.getName()).log(Level.SEVERE, null, ex);
        }
        new mainInterface().setVisible(false);
    }                                        

    private void btnnewstudentActionPerformed(java.awt.event.ActionEvent evt) {                                              
        new newBrrower().setVisible(true);
        new mainInterface().setVisible(false);
    }                                             

    private void btnstatisticsActionPerformed(java.awt.event.ActionEvent evt) {                                              
        new Statisticsf().setVisible(true);
        new mainInterface().setVisible(false);
    }                                             

    private void btnnewbookActionPerformed(java.awt.event.ActionEvent evt) {                                           
        new newBook().setVisible(true);
        new mainInterface().setVisible(false);
    }                                          

    private void btnrbook1ActionPerformed(java.awt.event.ActionEvent evt) {                                          
        new returnBook().setVisible(true);
        new mainInterface().setVisible(false);
    }                                         

    private void btnibook2ActionPerformed(java.awt.event.ActionEvent evt) {                                          
        try {
            new BorrowOp().setVisible(true);
        } catch (SQLException ex) {
            Logger.getLogger(mainInterface.class.getName()).log(Level.SEVERE, null, ex);
        }
        new mainInterface().setVisible(false);
    }                                         

    /**
     * @param args the command line arguments
     */
    public static void main(String args[]) {
        /* Set the Nimbus look and feel */
        //<editor-fold defaultstate="collapsed" desc=" Look and feel setting code (optional) ">
        /* If Nimbus (introduced in Java SE 6) is not available, stay with the default look and feel.
         * For details see http://download.oracle.com/javase/tutorial/uiswing/lookandfeel/plaf.html 
         */
        try {
            for (javax.swing.UIManager.LookAndFeelInfo info : javax.swing.UIManager.getInstalledLookAndFeels()) {
                if ("Nimbus".equals(info.getName())) {
                    javax.swing.UIManager.setLookAndFeel(info.getClassName());
                    break;
                }
            }
        } catch (ClassNotFoundException ex) {
            java.util.logging.Logger.getLogger(mainInterface.class.getName()).log(java.util.logging.Level.SEVERE, null, ex);
        } catch (InstantiationException ex) {
            java.util.logging.Logger.getLogger(mainInterface.class.getName()).log(java.util.logging.Level.SEVERE, null, ex);
        } catch (IllegalAccessException ex) {
            java.util.logging.Logger.getLogger(mainInterface.class.getName()).log(java.util.logging.Level.SEVERE, null, ex);
        } catch (javax.swing.UnsupportedLookAndFeelException ex) {
            java.util.logging.Logger.getLogger(mainInterface.class.getName()).log(java.util.logging.Level.SEVERE, null, ex);
        }
        //</editor-fold>

        /* Create and display the form */
        java.awt.EventQueue.invokeLater(new Runnable() {
            public void run() {

                new mainInterface().setVisible(true);
            }
        });
    }            
}
## 5-newBook
package libary;

import static com.sun.org.apache.xalan.internal.lib.ExsltDatetime.date;
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.sql.Statement;
import java.util.logging.Level;
import java.util.logging.Logger;
import javax.swing.JOptionPane;

public class newBook extends javax.swing.JFrame {

    Connection connection = null;
    Statement statement = null;
    ResultSet resultSet = null;
    String query;
    int curRow = 0;

    public newBook() {
        try {
            initComponents();
            generatenewbook();
        } catch (SQLException ex) {
            Logger.getLogger(newBook.class.getName()).log(Level.SEVERE, null, ex);
        }
    }

    /**
     * This method is called from within the constructor to initialize the form.
     * WARNING: Do NOT modify this code. The content of this method is always
     * regenerated by the Form Editor.
     */
    @SuppressWarnings("unchecked")

    // <editor-fold defaultstate="collapsed" desc="Generated Code">                          
    private void initComponents() {

        jPanel1 = new javax.swing.JPanel();
        jLabel1 = new javax.swing.JLabel();
        jLabel4 = new javax.swing.JLabel();
        txtdesc = new javax.swing.JTextField();
        cmbedition = new javax.swing.JComboBox<>();
        jLabel2 = new javax.swing.JLabel();
        jLabel5 = new javax.swing.JLabel();
        jLabel3 = new javax.swing.JLabel();
        btnback = new javax.swing.JButton();
        btnadd = new javax.swing.JButton();
        txtbid = new javax.swing.JTextField();
        txtpub = new javax.swing.JTextField();
        txtname = new javax.swing.JTextField();

        setDefaultCloseOperation(javax.swing.WindowConstants.EXIT_ON_CLOSE);
        getContentPane().setLayout(new javax.swing.BoxLayout(getContentPane(), javax.swing.BoxLayout.LINE_AXIS));

        jPanel1.setBackground(new java.awt.Color(204, 255, 204));
        jPanel1.setBorder(javax.swing.BorderFactory.createTitledBorder(javax.swing.BorderFactory.createLineBorder(new java.awt.Color(0, 204, 102)), "New Book", javax.swing.border.TitledBorder.DEFAULT_JUSTIFICATION, javax.swing.border.TitledBorder.DEFAULT_POSITION, new java.awt.Font("Tahoma", 1, 18), new java.awt.Color(0, 153, 153))); // NOI18N
        jPanel1.setMinimumSize(new java.awt.Dimension(450, 370));
        jPanel1.setLayout(null);

        jLabel1.setFont(new java.awt.Font("Tahoma", 1, 11)); // NOI18N
        jLabel1.setText("Book ID");
        jPanel1.add(jLabel1);
        jLabel1.setBounds(15, 38, 44, 14);

        jLabel4.setFont(new java.awt.Font("Tahoma", 1, 11)); // NOI18N
        jLabel4.setText("Publisher");
        jPanel1.add(jLabel4);
        jLabel4.setBounds(15, 152, 52, 14);

        txtdesc.setFont(new java.awt.Font("Tahoma", 1, 11)); // NOI18N
        jPanel1.add(txtdesc);
        txtdesc.setBounds(113, 187, 178, 20);

        cmbedition.setFont(new java.awt.Font("Tahoma", 1, 11)); // NOI18N
        cmbedition.setModel(new javax.swing.DefaultComboBoxModel<>(new String[] { "1", "2", "3", "4", "5", "6" }));
        jPanel1.add(cmbedition);
        cmbedition.setBounds(113, 111, 178, 20);

        jLabel2.setFont(new java.awt.Font("Tahoma", 1, 11)); // NOI18N
        jLabel2.setText("Name");
        jPanel1.add(jLabel2);
        jLabel2.setBounds(15, 76, 32, 14);

        jLabel5.setFont(new java.awt.Font("Tahoma", 1, 11)); // NOI18N
        jLabel5.setText("Description");
        jPanel1.add(jLabel5);
        jLabel5.setBounds(15, 190, 64, 14);

        jLabel3.setFont(new java.awt.Font("Tahoma", 1, 11)); // NOI18N
        jLabel3.setText("Edition");
        jPanel1.add(jLabel3);
        jLabel3.setBounds(15, 114, 38, 14);

        btnback.setFont(new java.awt.Font("Tahoma", 1, 14)); // NOI18N
        btnback.setForeground(new java.awt.Color(153, 0, 0));
        btnback.setText("Back");
        btnback.addActionListener(new java.awt.event.ActionListener() {
            public void actionPerformed(java.awt.event.ActionEvent evt) {
                btnbackActionPerformed(evt);
            }
        });
        jPanel1.add(btnback);
        btnback.setBounds(203, 240, 65, 31);

        btnadd.setFont(new java.awt.Font("Tahoma", 1, 14)); // NOI18N
        btnadd.setForeground(new java.awt.Color(0, 153, 153));
        btnadd.setText("Add");
        btnadd.addActionListener(new java.awt.event.ActionListener() {
            public void actionPerformed(java.awt.event.ActionEvent evt) {
                btnaddActionPerformed(evt);
            }
        });
        jPanel1.add(btnadd);
        btnadd.setBounds(124, 240, 61, 31);

        txtbid.setEditable(false);
        txtbid.setFont(new java.awt.Font("Tahoma", 1, 11)); // NOI18N
        jPanel1.add(txtbid);
        txtbid.setBounds(113, 35, 178, 20);

        txtpub.setFont(new java.awt.Font("Tahoma", 1, 11)); // NOI18N
        jPanel1.add(txtpub);
        txtpub.setBounds(113, 149, 178, 20);

        txtname.setFont(new java.awt.Font("Tahoma", 1, 11)); // NOI18N
        jPanel1.add(txtname);
        txtname.setBounds(113, 73, 178, 20);

        getContentPane().add(jPanel1);

        setSize(new java.awt.Dimension(519, 479));
        setLocationRelativeTo(null);
    }// </editor-fold>                        
public void doConnect() {
        try {
            String URL = "jdbc:mysql://localhost/libary?autoReconnect=true&useSSL=false";
            String username = "root";
            String password = "1234";
            connection = DriverManager.getConnection(URL, username, password);
            statement = connection.createStatement();
            System.out.println("here");
        } catch (SQLException ex) {
        }
    }

    public void generatenewbook() throws SQLException {

        doConnect();
        String d = "SELECT * FROM book ORDER BY bookid  DESC LIMIT 1";

        //    query="INSERT INTO libary.book (bookid, `BookName`, bookdescription, `releaseDate`, autherid) \n" +
//"	VALUES (" +();
        resultSet = statement.executeQuery(d);
        resultSet.next();
        int x = Integer.parseInt(resultSet.getString("bookid")) + 1;
        txtbid.setText(x + "");

    }

    private void btnbackActionPerformed(java.awt.event.ActionEvent evt) {                                        
        new newBook().setVisible(false);
        new mainInterface().setVisible(true);
    }                                       

    private void btnaddActionPerformed(java.awt.event.ActionEvent evt) {                                       
        query = "INSERT INTO libary.book (bookid, `BookName`,eddition, bookdescription,  autherid) \n"
                + "	VALUES (" + Integer.parseInt(txtbid.getText()) + ",'" + txtname.getText() + "'," + Integer.parseInt(cmbedition.getSelectedItem().toString()) + ",'" + txtdesc.getText() + "'," + Integer.parseInt(txtpub.getText()) + ");";

        try {
            int x = statement.executeUpdate(query);
            if (x == 1) {
                JOptionPane.showMessageDialog(this, "new book added");

            } else {
                JOptionPane.showMessageDialog(this, "not added");

            }
        } catch (SQLException ex) {
            Logger.getLogger(newBook.class.getName()).log(Level.SEVERE, null, ex);
        }


    }                                      

    /**
     * @param args the command line arguments
     */
    public static void main(String args[]) {
        /* Set the Nimbus look and feel */
        //<editor-fold defaultstate="collapsed" desc=" Look and feel setting code (optional) ">
        /* If Nimbus (introduced in Java SE 6) is not available, stay with the default look and feel.
         * For details see http://download.oracle.com/javase/tutorial/uiswing/lookandfeel/plaf.html 
         */
        try {
            for (javax.swing.UIManager.LookAndFeelInfo info : javax.swing.UIManager.getInstalledLookAndFeels()) {
                if ("Nimbus".equals(info.getName())) {
                    javax.swing.UIManager.setLookAndFeel(info.getClassName());
                    break;
                }
            }
        } catch (ClassNotFoundException ex) {
            java.util.logging.Logger.getLogger(newBook.class.getName()).log(java.util.logging.Level.SEVERE, null, ex);
        } catch (InstantiationException ex) {
            java.util.logging.Logger.getLogger(newBook.class.getName()).log(java.util.logging.Level.SEVERE, null, ex);
        } catch (IllegalAccessException ex) {
            java.util.logging.Logger.getLogger(newBook.class.getName()).log(java.util.logging.Level.SEVERE, null, ex);
        } catch (javax.swing.UnsupportedLookAndFeelException ex) {
            java.util.logging.Logger.getLogger(newBook.class.getName()).log(java.util.logging.Level.SEVERE, null, ex);
        }
        //</editor-fold>

        /* Create and display the form */
        java.awt.EventQueue.invokeLater(new Runnable() {
            public void run() {
                new newBook().setVisible(true);
            }
        });
    }                  
}
## 6-newBrrower
package libary;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.sql.Statement;
import java.util.logging.Level;
import java.util.logging.Logger;
import javax.swing.JOptionPane;

public final class newBrrower extends javax.swing.JFrame {

    Connection connection = null;
    Statement statement = null;
    ResultSet resultSet = null;
    String query;
    int curRow = 0;

    public newBrrower() {
        try {
            initComponents();
            generatenewBrrowe();
        } catch (SQLException ex) {
            Logger.getLogger(newBrrower.class.getName()).log(Level.SEVERE, null, ex);
        }
    }
    @SuppressWarnings("unchecked")
    // <editor-fold defaultstate="collapsed" desc="Generated Code">                          
    private void initComponents() {

        jPanel1 = new javax.swing.JPanel();
        txtsid = new javax.swing.JTextField();
        jLabel1 = new javax.swing.JLabel();
        txtname = new javax.swing.JTextField();
        btnregister = new javax.swing.JButton();
        btnback = new javax.swing.JButton();
        txtbranch = new javax.swing.JTextField();
        jLabel2 = new javax.swing.JLabel();
        txtfname = new javax.swing.JTextField();
        jLabel3 = new javax.swing.JLabel();
        jLabel4 = new javax.swing.JLabel();
        jLabel5 = new javax.swing.JLabel();
        jLabel8 = new javax.swing.JLabel();
        txtbranch1 = new javax.swing.JTextField();
        txtbranch2 = new javax.swing.JTextField();
        jPanel2 = new javax.swing.JPanel();

        setDefaultCloseOperation(javax.swing.WindowConstants.EXIT_ON_CLOSE);
        getContentPane().setLayout(null);

        jPanel1.setBackground(new java.awt.Color(204, 255, 204));
        jPanel1.setBorder(javax.swing.BorderFactory.createTitledBorder(javax.swing.BorderFactory.createLineBorder(new java.awt.Color(102, 255, 51)), "New Borrower", javax.swing.border.TitledBorder.DEFAULT_JUSTIFICATION, javax.swing.border.TitledBorder.DEFAULT_POSITION, new java.awt.Font("Tahoma", 1, 24), new java.awt.Color(204, 51, 0))); // NOI18N
        jPanel1.setLayout(null);

        txtsid.setEditable(false);
        jPanel1.add(txtsid);
        txtsid.setBounds(220, 50, 180, 20);

        jLabel1.setFont(new java.awt.Font("Tahoma", 1, 12)); // NOI18N
        jLabel1.setText("Borrower  ID");
        jPanel1.add(jLabel1);
        jLabel1.setBounds(100, 50, 90, 15);
        jPanel1.add(txtname);
        txtname.setBounds(219, 80, 180, 20);

        btnregister.setFont(new java.awt.Font("Tahoma", 1, 14)); // NOI18N
        btnregister.setForeground(new java.awt.Color(0, 0, 153));
        btnregister.setText("Add");
        btnregister.addActionListener(new java.awt.event.ActionListener() {
            public void actionPerformed(java.awt.event.ActionEvent evt) {
                btnregisterActionPerformed(evt);
            }
        });
        jPanel1.add(btnregister);
        btnregister.setBounds(220, 300, 80, 30);

        btnback.setFont(new java.awt.Font("Tahoma", 1, 14)); // NOI18N
        btnback.setForeground(new java.awt.Color(153, 0, 0));
        btnback.setText("Back");
        btnback.addActionListener(new java.awt.event.ActionListener() {
            public void actionPerformed(java.awt.event.ActionEvent evt) {
                btnbackActionPerformed(evt);
            }
        });
        jPanel1.add(btnback);
        btnback.setBounds(310, 300, 70, 30);
        jPanel1.add(txtbranch);
        txtbranch.setBounds(220, 240, 180, 20);

        jLabel2.setFont(new java.awt.Font("Tahoma", 1, 12)); // NOI18N
        jLabel2.setText("Name");
        jPanel1.add(jLabel2);
        jLabel2.setBounds(110, 80, 40, 15);
        jPanel1.add(txtfname);
        txtfname.setBounds(220, 120, 180, 20);

        jLabel3.setFont(new java.awt.Font("Tahoma", 1, 12)); // NOI18N
        jLabel3.setText("Family Name");
        jPanel1.add(jLabel3);
        jLabel3.setBounds(110, 120, 74, 15);

        jLabel4.setFont(new java.awt.Font("Tahoma", 1, 12)); // NOI18N
        jLabel4.setText("Address");
        jPanel1.add(jLabel4);
        jLabel4.setBounds(110, 160, 49, 15);

        jLabel5.setFont(new java.awt.Font("Tahoma", 1, 12)); // NOI18N
        jLabel5.setText("Email");
        jPanel1.add(jLabel5);
        jLabel5.setBounds(110, 240, 33, 15);

        jLabel8.setFont(new java.awt.Font("Tahoma", 1, 12)); // NOI18N
        jLabel8.setText("Phone");
        jPanel1.add(jLabel8);
        jLabel8.setBounds(110, 200, 39, 15);
        jPanel1.add(txtbranch1);
        txtbranch1.setBounds(220, 160, 180, 20);
        jPanel1.add(txtbranch2);
        txtbranch2.setBounds(220, 200, 180, 20);

        getContentPane().add(jPanel1);
        jPanel1.setBounds(39, 30, 450, 370);

        jPanel2.setBackground(new java.awt.Color(0, 102, 102));
        jPanel2.setLayout(null);
        getContentPane().add(jPanel2);
        jPanel2.setBounds(0, 0, 530, 430);

        setSize(new java.awt.Dimension(542, 469));
        setLocationRelativeTo(null);
    }// </editor-fold>                        
   public void doConnect() {
        try {
            String URL = "jdbc:mysql://localhost/libary?autoReconnect=true&useSSL=false";
            String username = "root";
            String password = "1234";
            connection = DriverManager.getConnection(URL, username, password);
            statement = connection.createStatement();
            System.out.println("here");
        } catch (SQLException ex) {
        }
    }

    public void generatenewBrrowe() throws SQLException {

        doConnect();
        String d = "SELECT * FROM borrower ORDER BY ID  DESC LIMIT 1";

        //    query="INSERT INTO libary.book (bookid, `BookName`, bookdescription, `releaseDate`, autherid) \n" +
//"	VALUES (" +();
        resultSet = statement.executeQuery(d);
        resultSet.next();
        int x = Integer.parseInt(resultSet.getString("ID")) + 1;
        txtsid.setText(x + "");

    }

    private void btnregisterActionPerformed(java.awt.event.ActionEvent evt) {                                            
        query = "INSERT INTO libary.borrower (ID,fname , lname, address, mobie, email) VALUES (" + Integer.parseInt(txtsid.getText()) + ",'" + txtname.getText() +"','"+txtfname.getText()+"','" + txtbranch1.getText() + "','" + txtbranch2.getText() + "','" + txtbranch.getText() +"');";
        try {
            int x = statement.executeUpdate(query);
            if (x == 1) {
                JOptionPane.showMessageDialog(this, "new browwer added");
            } else {
                JOptionPane.showMessageDialog(this, "not added");
            }
        } catch (SQLException ex) {
            Logger.getLogger(newBrrower.class.getName()).log(Level.SEVERE, null, ex);
        }
    }                                           

    private void btnbackActionPerformed(java.awt.event.ActionEvent evt) {                                        
        new newBrrower().setVisible(false);
        new mainInterface().setVisible(true);
        
    }                                       
    public static void main(String args[]) {
        /* Set the Nimbus look and feel */
        //<editor-fold defaultstate="collapsed" desc=" Look and feel setting code (optional) ">
        /* If Nimbus (introduced in Java SE 6) is not available, stay with the default look and feel.
         * For details see http://download.oracle.com/javase/tutorial/uiswing/lookandfeel/plaf.html 
         */
        try {
            for (javax.swing.UIManager.LookAndFeelInfo info : javax.swing.UIManager.getInstalledLookAndFeels()) {
                if ("Nimbus".equals(info.getName())) {
                    javax.swing.UIManager.setLookAndFeel(info.getClassName());
                    break;
                }
            }
        } catch (ClassNotFoundException ex) {
            java.util.logging.Logger.getLogger(newBrrower.class.getName()).log(java.util.logging.Level.SEVERE, null, ex);
        } catch (InstantiationException ex) {
            java.util.logging.Logger.getLogger(newBrrower.class.getName()).log(java.util.logging.Level.SEVERE, null, ex);
        } catch (IllegalAccessException ex) {
            java.util.logging.Logger.getLogger(newBrrower.class.getName()).log(java.util.logging.Level.SEVERE, null, ex);
        } catch (javax.swing.UnsupportedLookAndFeelException ex) {
            java.util.logging.Logger.getLogger(newBrrower.class.getName()).log(java.util.logging.Level.SEVERE, null, ex);
        }
        //</editor-fold>

        /* Create and display the form */
        java.awt.EventQueue.invokeLater(new Runnable() {
            public void run() {
                new newBrrower().setVisible(true);
            }
        });
    }
7-returnBook
package libary;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.sql.Statement;
import java.text.DateFormat;
import java.text.SimpleDateFormat;
import java.time.LocalDate;
import java.util.logging.Level;
import java.util.logging.Logger;
import javax.swing.JOptionPane;


public class returnBook extends javax.swing.JFrame {

  DateFormat dateFormat = new SimpleDateFormat("yyyy-MM-dd");
    Connection connection = null;
    Statement statement = null;
    ResultSet resultSet = null;
    int ser=0;
    String query;
    int curRow = 0;
    public returnBook() {
        initComponents();
    }
    @SuppressWarnings("unchecked")
    // <editor-fold defaultstate="collapsed" desc="Generated Code">                          
    private void initComponents() {

        jPanel1 = new javax.swing.JPanel();
        jLabel1 = new javax.swing.JLabel();
        t1 = new javax.swing.JTextField();
        btnregister = new javax.swing.JButton();
        btnback = new javax.swing.JButton();
        t6 = new javax.swing.JTextField();
        jLabel2 = new javax.swing.JLabel();
        jLabel5 = new javax.swing.JLabel();
        jLabel8 = new javax.swing.JLabel();
        t5 = new javax.swing.JTextField();
        t2 = new javax.swing.JTextField();
        jPanel2 = new javax.swing.JPanel();

        setDefaultCloseOperation(javax.swing.WindowConstants.EXIT_ON_CLOSE);
        getContentPane().setLayout(null);

        jPanel1.setBackground(new java.awt.Color(204, 255, 204));
        jPanel1.setBorder(javax.swing.BorderFactory.createTitledBorder(javax.swing.BorderFactory.createLineBorder(new java.awt.Color(102, 255, 51)), "Return Book", javax.swing.border.TitledBorder.DEFAULT_JUSTIFICATION, javax.swing.border.TitledBorder.DEFAULT_POSITION, new java.awt.Font("Tahoma", 1, 24), new java.awt.Color(204, 51, 0))); // NOI18N
        jPanel1.setLayout(null);

        jLabel1.setFont(new java.awt.Font("Tahoma", 1, 12)); // NOI18N
        jLabel1.setText("Book  ID");
        jPanel1.add(jLabel1);
        jLabel1.setBounds(90, 50, 90, 15);

        t1.addMouseListener(new java.awt.event.MouseAdapter() {
            public void mouseExited(java.awt.event.MouseEvent evt) {
                t1MouseExited(evt);
            }
        });
        jPanel1.add(t1);
        t1.setBounds(220, 50, 180, 20);

        btnregister.setFont(new java.awt.Font("Tahoma", 1, 14)); // NOI18N
        btnregister.setForeground(new java.awt.Color(0, 0, 153));
        btnregister.setText("Return");
        btnregister.addActionListener(new java.awt.event.ActionListener() {
            public void actionPerformed(java.awt.event.ActionEvent evt) {
                btnregisterActionPerformed(evt);
            }
        });
        jPanel1.add(btnregister);
        btnregister.setBounds(110, 220, 80, 30);

        btnback.setFont(new java.awt.Font("Tahoma", 1, 14)); // NOI18N
        btnback.setForeground(new java.awt.Color(153, 0, 0));
        btnback.setText("Back");
        btnback.addActionListener(new java.awt.event.ActionListener() {
            public void actionPerformed(java.awt.event.ActionEvent evt) {
                btnbackActionPerformed(evt);
            }
        });
        jPanel1.add(btnback);
        btnback.setBounds(250, 220, 70, 30);
        jPanel1.add(t6);
        t6.setBounds(220, 160, 180, 20);

        jLabel2.setFont(new java.awt.Font("Tahoma", 1, 12)); // NOI18N
        jLabel2.setText("Borrower ID");
        jPanel1.add(jLabel2);
        jLabel2.setBounds(90, 80, 80, 15);

        jLabel5.setFont(new java.awt.Font("Tahoma", 1, 12)); // NOI18N
        jLabel5.setText("Date of Return");
        jPanel1.add(jLabel5);
        jLabel5.setBounds(80, 160, 100, 15);

        jLabel8.setFont(new java.awt.Font("Tahoma", 1, 12)); // NOI18N
        jLabel8.setText("Date of Borrow");
        jPanel1.add(jLabel8);
        jLabel8.setBounds(80, 120, 95, 15);

        t5.setEditable(false);
        jPanel1.add(t5);
        t5.setBounds(220, 120, 180, 20);

        t2.setEditable(false);
        jPanel1.add(t2);
        t2.setBounds(219, 80, 180, 20);

        getContentPane().add(jPanel1);
        jPanel1.setBounds(39, 30, 420, 290);

        jPanel2.setBackground(new java.awt.Color(0, 102, 102));
        jPanel2.setLayout(null);
        getContentPane().add(jPanel2);
        jPanel2.setBounds(0, 0, 500, 360);

        setSize(new java.awt.Dimension(516, 399));
        setLocationRelativeTo(null);
    }// </editor-fold>                        
public void doConnect( ) 
    {
        try 
        {
            String URL = "jdbc:mysql://localhost/libary?autoReconnect=true&useSSL=false";
            String username = "root";
            String password = "1234";
  connection = DriverManager.getConnection(URL, username, password);
            statement =   connection.createStatement();
  System.out.println("here");
        } catch (SQLException ex) 
        {     
        }
    } 
    private void btnregisterActionPerformed(java.awt.event.ActionEvent evt) {                                            
      try {
          doConnect();
           LocalDate date1 = LocalDate.parse(t6.getText());
          String d="update borrowbook set status = 1 and enddate = '" + date1 +"' where id = " + ser ;
          
          
          
          int r=statement.executeUpdate(d);
          
          if (r==1){
              JOptionPane.showMessageDialog(this,"the book return sucssefully");   
          }
          else {
              JOptionPane.showMessageDialog(this,"faild return book");         
          }
      } catch (SQLException ex) {
          Logger.getLogger(returnBook.class.getName()).log(Level.SEVERE, null, ex);
      }
        
    }                                           

    private void btnbackActionPerformed(java.awt.event.ActionEvent evt) {                                        
        new returnBook().setVisible(false);
        new mainInterface().setVisible(true);
    }                                       

    private void t1MouseExited(java.awt.event.MouseEvent evt) {                               
          doConnect();
                    String d="SELECT * FROM borrowbook where bookid = " +Integer.parseInt(t1.getText());
                   
                   
                   try {
                       //    query="INSERT INTO libary.book (bookid, `BookName`, bookdescription, `releaseDate`, autherid) \n" +
//"	VALUES (" +();

               resultSet=statement.executeQuery(d);
                   } catch (SQLException ex) {
                       Logger.getLogger(BorrowOp.class.getName()).log(Level.SEVERE, null, ex);
                   }
      try {
          if (resultSet.next() ) {
              
              ser=Integer.parseInt(resultSet.getString("id"));
              t2.setText(resultSet.getString("BorrowerId"));
             
              t5.setText(resultSet.getString("bdate"));
              t6.setText(resultSet.getString("enddate"));
              
              
              
          }
          else {
              JOptionPane.showMessageDialog(this,"there is no book");         
          }
      } catch (SQLException ex) {
          Logger.getLogger(returnBook.class.getName()).log(Level.SEVERE, null, ex);
      }
    }                              

    /**
     * @param args the command line arguments
     */
    public static void main(String args[]) {
        /* Set the Nimbus look and feel */
        //<editor-fold defaultstate="collapsed" desc=" Look and feel setting code (optional) ">
        /* If Nimbus (introduced in Java SE 6) is not available, stay with the default look and feel.
         * For details see http://download.oracle.com/javase/tutorial/uiswing/lookandfeel/plaf.html 
         */
        try {
            for (javax.swing.UIManager.LookAndFeelInfo info : javax.swing.UIManager.getInstalledLookAndFeels()) {
                if ("Nimbus".equals(info.getName())) {
                    javax.swing.UIManager.setLookAndFeel(info.getClassName());
                    break;
                }
            }
        } catch (ClassNotFoundException ex) {
            java.util.logging.Logger.getLogger(returnBook.class.getName()).log(java.util.logging.Level.SEVERE, null, ex);
        } catch (InstantiationException ex) {
            java.util.logging.Logger.getLogger(returnBook.class.getName()).log(java.util.logging.Level.SEVERE, null, ex);
        } catch (IllegalAccessException ex) {
            java.util.logging.Logger.getLogger(returnBook.class.getName()).log(java.util.logging.Level.SEVERE, null, ex);
        } catch (javax.swing.UnsupportedLookAndFeelException ex) {
            java.util.logging.Logger.getLogger(returnBook.class.getName()).log(java.util.logging.Level.SEVERE, null, ex);
        }
        //</editor-fold>

        /* Create and display the form */
        java.awt.EventQueue.invokeLater(new Runnable() {
            public void run() {
                new returnBook().setVisible(true);
            }
        });
    }                 
}
## 8-splashClass
package libary;

/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */
import java.util.logging.Level;
import java.util.logging.Logger;
import javax.swing.JFrame;

public class splashClass extends JFrame {

    public static void main(String arg[]) {
        splashDemo sp = new splashDemo();
        sp.setVisible(true);

        for (int i = 0; i <= 100; i++) {
            try {
                Thread.sleep(40);
                sp.load.setText("Loading..." + i);
                sp.splash.setValue(i);
                if (i == 100) {
                    sp.setVisible(false);
                    new Login().setVisible(false);
                    new mainInterface().setVisible(true);
                }
            } catch (InterruptedException ex) {
                Logger.getLogger(splashClass.class.getName()).log(Level.SEVERE, null, ex);
            }
        }
    }
}
## 9-splashDemo
package libary;

import java.util.logging.Level;
import java.util.logging.Logger;

public class splashDemo extends javax.swing.JFrame {

    public splashDemo() {
        initComponents();

    }
    @SuppressWarnings("unchecked")
    // <editor-fold defaultstate="collapsed" desc="Generated Code">                          
    private void initComponents() {

        jPanel2 = new javax.swing.JPanel();
        jPanel1 = new javax.swing.JPanel();
        load = new javax.swing.JLabel();
        splash = new javax.swing.JProgressBar();
        jPanel3 = new javax.swing.JPanel();

        javax.swing.GroupLayout jPanel2Layout = new javax.swing.GroupLayout(jPanel2);
        jPanel2.setLayout(jPanel2Layout);
        jPanel2Layout.setHorizontalGroup(
            jPanel2Layout.createParallelGroup(javax.swing.GroupLayout.Alignment.LEADING)
            .addGap(0, 100, Short.MAX_VALUE)
        );
        jPanel2Layout.setVerticalGroup(
            jPanel2Layout.createParallelGroup(javax.swing.GroupLayout.Alignment.LEADING)
            .addGap(0, 100, Short.MAX_VALUE)
        );

        setDefaultCloseOperation(javax.swing.WindowConstants.EXIT_ON_CLOSE);
        getContentPane().setLayout(null);

        jPanel1.setBackground(new java.awt.Color(0, 0, 0));
        jPanel1.setLayout(null);

        load.setBackground(new java.awt.Color(204, 204, 204));
        load.setFont(new java.awt.Font("Tw Cen MT Condensed Extra Bold", 1, 18)); // NOI18N
        load.setForeground(new java.awt.Color(255, 255, 255));
        load.setText("Loading...");
        jPanel1.add(load);
        load.setBounds(230, 20, 160, 20);

        splash.setBackground(new java.awt.Color(153, 153, 255));
        splash.setForeground(new java.awt.Color(0, 0, 255));
        splash.setBorder(javax.swing.BorderFactory.createBevelBorder(javax.swing.border.BevelBorder.RAISED));
        jPanel1.add(splash);
        splash.setBounds(10, 43, 520, 20);

        getContentPane().add(jPanel1);
        jPanel1.setBounds(0, 250, 540, 80);

        jPanel3.setBackground(new java.awt.Color(255, 153, 153));

        javax.swing.GroupLayout jPanel3Layout = new javax.swing.GroupLayout(jPanel3);
        jPanel3.setLayout(jPanel3Layout);
        jPanel3Layout.setHorizontalGroup(
            jPanel3Layout.createParallelGroup(javax.swing.GroupLayout.Alignment.LEADING)
            .addGap(0, 540, Short.MAX_VALUE)
        );
        jPanel3Layout.setVerticalGroup(
            jPanel3Layout.createParallelGroup(javax.swing.GroupLayout.Alignment.LEADING)
            .addGap(0, 250, Short.MAX_VALUE)
        );

        getContentPane().add(jPanel3);
        jPanel3.setBounds(0, 0, 540, 250);

        setSize(new java.awt.Dimension(557, 370));
        setLocationRelativeTo(null);
    }// </editor-fold>                        

    /**
     * @param args the command line arguments
     */
    public static void main(String args[]) {
        new splashDemo().setVisible(true);

        java.awt.EventQueue.invokeLater(new Runnable() {
            public void run() {
                for (int i = 0; i <= 100; i++) {
                    try {
                        Thread.sleep(40);
                        new splashDemo().load.setText("Loading..." + i);
                        new splashDemo().splash.setValue(i);
                        if (i == 100) {
                            new splashDemo().setVisible(false);

                            new mainInterface().setVisible(true);
                        }
                    } catch (InterruptedException ex) {
                        Logger.getLogger(splashClass.class.getName()).log(Level.SEVERE, null, ex);
                    }
                }
            }
        });
}
