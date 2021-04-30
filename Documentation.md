## MainWindow Class

The MainWindow class is a subclass of the Qt::QMainWindow class, which acts as the base template for the application.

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

## Console

The Console class is the base for both the cereal terminal and the serial monitor, and handles displaying text as well as allowing users to input commands via text.

To begin, we construct our console object, which is essentially a QPlainTextEdit object. We then configure the document and color palette and insert the cereal terminal prompt.

```c++
Console::Console(QWidget *parent) :
  QPlainTextEdit(parent) {
  document()->setMaximumBlockCount(100);
  QPalette p = palette();
  p.setColor(QPalette::Base, Qt::black);
  p.setColor(QPalette::Text, Qt::white);
  p.setColor(QPalette::Highlight, Qt::white);
  p.setColor(QPalette::HighlightedText, Qt::black);
  setPalette(p);
  insertPlainText("cereal > ");
  min_pos = textCursor().position();
}
```

### Methods

```c++
void Console::putData(const QByteArray &data); // Displays data from serial port to console window
void Console::keyPressEvent(QKeyEvent *e); // Handles user keypresses (displaying entered text, sending commands to MainWindow)
void Console::mouseMoveEvent(QMouseEvent *e); // Handles user mouse selection (highlighting text, moving text cursor)
void Console::commandOutput(QString result); // Displays output of entered command
```

## SettingsDialog

The SettingsDialog is a UI element where the settings for the serial connection can be modified.

We initialize the SettingsDialog by connecting the various UI buttons to their respective methods, populating the available serial port options, and updating the current settings.
```c++
SettingsDialog::SettingsDialog(QWidget *parent) :
  QDialog(parent),
  m_ui(new Ui::SettingsDialog),
  m_intValidator(new QIntValidator(0, 4000000, this)) {
  m_ui->setupUi(this);

  m_ui->baudRateBox->setInsertPolicy(QComboBox::NoInsert);

  connect(m_ui->applyButton, &QPushButton::clicked,
          this, &SettingsDialog::apply);
  connect(m_ui->serialPortInfoListBox, QOverload<int>::of(&QComboBox::currentIndexChanged),
          this, &SettingsDialog::showPortInfo);
  connect(m_ui->baudRateBox,  QOverload<int>::of(&QComboBox::currentIndexChanged),
          this, &SettingsDialog::checkCustomBaudRatePolicy);
  connect(m_ui->serialPortInfoListBox, QOverload<int>::of(&QComboBox::currentIndexChanged),
          this, &SettingsDialog::checkCustomDevicePathPolicy);

  fillPortsParameters();
  fillPortsInfo();

  updateSettings();
}
```

### Methods

```c++
SettingsDialog::Settings SettingsDialog::settings() const; // Returns a pointer to the currently selected settings
void SettingsDialog::showPortInfo(int idx); // Displays available information on the selected serial port
void SettingsDialog::apply(); // Updates current settings
void SettingsDialog::checkCustomBaudRatePolicy(int idx); // Checks if custom baudrate is within valid range
void SettingsDialog::checkCustomDevicePathPolicy(int idx); // Checks if custom port path is valid
void SettingsDialog::fillPortsParameters(); // Populates option boxes in UI
void SettingsDialog::fillPortsInfo(); // Populates port information fields
void SettingsDialog::updateSettings(); // Sets current settings values to user-selected values
void SettingsDialog::setBaud(int baud); // Sets baudrate to value entered via terminal
```
## Chart Class

The Chart class handles the display and the processing of incoming serial data. The Chart class inherits the `QChart` class, which manages the graphical representation of charts. The Chart class contains a vector of `SerialSignal` objects which each define an incoming serial signal. The `SerialSignal` objects are dynamically created upon receiving a new signal over the serial connection.

The Chart object is constructed by initializing the inherited `QChart` with the type `Qchart::ChartTypeCartesian`. The full constructor is shown below:

```c++
Chart::Chart(QGraphicsItem *parent, Qt::WindowFlags wFlags):
  QChart(QChart::ChartTypeCartesian, parent, wFlags),
  m_timeDomain(true),
  m_autoYScaling(true),
  m_axisYSymmetric(false),
  m_axisYSmooth(false),
  m_axisYSmooth_mult(DEFAULT_SMOOTH),
  m_axisX(new QValueAxis()),
  m_axisY(new QValueAxis()),
  m_newlines(0),
  m_data_recieved(false),
  m_delimiters{"\t", ";", ",", " "} {

  addAxis(m_axisX, Qt::AlignBottom);
  addAxis(m_axisY, Qt::AlignLeft);

  m_axisX->setTickCount(DEFAULT_X_TICKS);
  m_axisY->setTickCount(DEFAULT_Y_TICKS);
  m_axisX->setRange(0, TDOMAIN_RANGE);
  m_axisY->setRange(-DEFAULT_Y_RANGE, DEFAULT_Y_RANGE);

  legend()->setVisible(true);
  legend()->setAlignment(Qt::AlignTop);
  legend()->attachToChart();
}
```

Various setting such as the x-axis and y-axis ranges, tick counts, the legend alignment and visibility, and other chart properties are initialized to their default states.

### Methods

```c++
void plotSerialSignals(QString);
void dynamicAddSeries(int);
void autoScrollX(qreal);
void autoScaleY(qreal);
void eraseNotDisplayed();
void dynamicAxisX(qreal);
void clearChart();
void setTimeDomain();
void setSampleDomain();
void setXRange(qreal);
void setYRange(qreal, qreal);
bool rename(QString, QString);
```
