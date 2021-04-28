## MainWindow Class

The MainWindow class is a subclass of the Qt::QMainWindow class, which acts as the base template for the application.

### MainWindow 

To begin, we define each of MainWindow's objects, assigning them to the function pointers defined in `mainwindow.h`.
```c++
MainWindow::MainWindow(QWidget *parent) :
  QMainWindow(parent),
  m_ui(new Ui::MainWindow),
  m_status(new QLabel),
  m_console(new Console),
  m_terminal(new Console),
  m_settings(new SettingsDialog),
  m_serial(new QSerialPort(this)),
  m_chart(new Chart)
```

Here we configure the various objects and establish Qt signal and slot connections between the different class objects. This allows for easy event handling and data transfer between objects.

```c++
  m_ui->setupUi(this);
  m_console->setEnabled(false);
  m_console->setReadOnly(true);
  m_console->clear();
  m_terminal->setEnabled(true);
  m_terminal->setLocalEchoEnabled(true);
  m_ui->dockWidget_2->setAllowedAreas(Qt::BottomDockWidgetArea);
  m_ui->dockWidget_2->setWidget(m_terminal);


  setCentralWidget(m_console);

  m_ui->actionConnect->setEnabled(true);
  m_ui->actionDisconnect->setEnabled(false);
  m_ui->actionQuit->setEnabled(true);
  m_ui->actionConfigure->setEnabled(true);

  m_ui->statusBar->addWidget(m_status);

  m_chart->legend()->show();
  m_chart->setAnimationOptions(QChart::NoAnimation);
  m_chart->resize(400, 70);
  QChartView *chartView = new QChartView(m_chart);
  chartView->setRenderHint(QPainter::Antialiasing);

  m_ui->dockWidget->setWidget(chartView);
  m_ui->dockWidget->show();

  initActionsConnections();
  connect(m_serial, &QSerialPort::errorOccurred, this, &MainWindow::handleError);
  connect(m_serial, &QSerialPort::readyRead, this, &MainWindow::readData);
  connect(m_console, &Console::getData, this, &MainWindow::writeData);
  connect(m_terminal, &Console::getData, this, &MainWindow::writeData);
  connect(m_terminal, &Console::sendCommand, this, &MainWindow::runCommand);
  connect(this, &MainWindow::commandResponse, m_terminal, &Console::commandOutput);
```

### Methods

```c++
void MainWindow::openSerialPort(); // Configures and opens serial port connection
void MainWindow::closeSerialPort(); // Closes serial connection
void MainWindow::about(); // Displays about message
void MainWindow::writeData(const QByteArray &data); // Writes data to serial port
void MainWindow::readData(); // reads data from serial port, sends received buffer to console and chart objects
void MainWindow::handleError(); // handles errors related to serial port
void MainWindow::initActionsConnections(); // initializes connections between ui elements and methods
void MainWindow::showStatusMessage(const QString &message); // displays message on bottom status bar
void MainWindow::showTerminal(); // unhide cereal terminal
void MainWindow::showPlotter(); // unhide serial plotter
void MainWindow::runCommand(QString command); // runs user command from cereal terminal
```

