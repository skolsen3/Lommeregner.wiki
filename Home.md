Welcome to the Lommeregner wiki!

package lommeregner;

import java.awt.EventQueue;
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;


import javax.swing.JButton;
import javax.swing.JFrame;
import javax.swing.JTextField;



public class Lommeregner {
	
	//Her defineres diverse variabler, som bliver brugt i dannelsen af lommeregneren.
	
	//Rammen som bestemmer størrelse og forhold for hele lommeregneren
	private JFrame Ramme;
	//Tekstfeltet er det felt som brugeren af lommeregneren kan se.
	private JTextField Tekstfelt;
	//Det andet tal, som lommeregneren bruger, i x-y vil Førstetal være x
	private double Førstetal;
	//Det førte tal, som lommeregneren bruger, i x-y vil Andettal være y
	private double Andettal;
	//I String'en Operation, husker lommeregneren hvilken operation der skal regnes med.
	private String Operation;

	
	//Hver gang et nyt til skal indtastes i Tekstfeltet, bliver den først valideret, og derefter indtastet via denne metode.
	//Metoden validerer tal, inden de bliver tastet ind, for at undgå ulovlige argumenter, så der ikke opstår fejl, grundet fx. 2 punktummer i træk.
	private void valideringsmetode(String Knaptekst) {
		//Tasten "0" og "." skal ignoreres af valideringsmetoden og går derfor udenom
		//Hvis tasten "0" eller "." bliver brugt går det galt, hvis den bruger den samme metode som de andre tal, de er nemlig sikret imod at ende på .0, for at compare-metoden virker korrekt. (Se mere i rapporten) 
		if(Knaptekst=="0" || Knaptekst == ".") {
			Tekstfelt.setText(Tekstfelt.getText()+Knaptekst);
		}
		else {
			//
			String UvalideretTekstfelt = Tekstfelt.getText() + Knaptekst; 
			double Valideringstal = Double.parseDouble(UvalideretTekstfelt);
			String ValideringsStreng = String.valueOf(Valideringstal);
			//Metoden Double.parseDouble returnerer et tal der slutter med .0 hvis den får et heltal.
			//
				if (ValideringsStreng.endsWith(".0") ) {
					ValideringsStreng=ValideringsStreng.substring(0,ValideringsStreng.length()-2);
					}
				//Undersøger om valideringsstrengen og det uvaliderede tekstfelt er ens.
			if (ValideringsStreng.compareTo(UvalideretTekstfelt)==0) {
			Tekstfelt.setText(UvalideretTekstfelt);
			}
			else {
				//Hvis ikke tallet kan valideres printes NEJ, i Konsollen.
			System.out.println("NEJ");
		}	
		
	}
		
}

	
	
	/**
	 * Launch the application.
	 */
	public static void main(String[] args) {
		EventQueue.invokeLater(new Runnable() {
			public void run() {
				try {
					Lommeregner window = new Lommeregner();
					window.Ramme.setVisible(true);
				} catch (Exception e) {
					e.printStackTrace();
				}
			}
		});
	}

	/**
	 * Create the application.
	 */
	public Lommeregner() {
		initialize();
	}

	/**
	 * Initialize the contents of the frame.
	 */
	private void initialize() {
		Ramme = new JFrame();
		Ramme.setBounds(100, 100, 300, 450);
		Ramme.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
		Ramme.getContentPane().setLayout(null);
		
		//Linje 1 
		
				Tekstfelt = new JTextField();
				Tekstfelt.setBounds (22, 13, 236, 44); 
				Ramme.getContentPane().add(Tekstfelt);
				Tekstfelt.setColumns(10);
						
		//Linje 2 
				//Indeholder: Knap7, Knap8, Knap9 og KnapPlus
				
				//Knap7
				
				JButton Knap7 = new JButton("7");
				Knap7.addActionListener(new ActionListener() {
					public void actionPerformed(ActionEvent e) {
						valideringsmetode(Knap7.getText());
					}
				});
				Knap7.setBounds(22, (13+44), (236/4), 44);
				Ramme.getContentPane().add(Knap7);
			
				//Knap8
				
				JButton Knap8 = new JButton("8");
				Knap8.addActionListener(new ActionListener() {
					public void actionPerformed(ActionEvent e) {
						valideringsmetode(Knap8.getText());
					}
				});
				Knap8.setBounds(22+236/4, (13+44), (236/4), 44);
				Ramme.getContentPane().add(Knap8);
				
				//Knap 9
				
				JButton Knap9 = new JButton("9");
				Knap9.addActionListener(new ActionListener() {
					public void actionPerformed(ActionEvent e) {
						valideringsmetode(Knap9.getText());
					}
				});
				Knap9.setBounds(22+(236/4)*2, (13+44), (236/4), 44);
				Ramme.getContentPane().add(Knap9);
				
				//KnapPlus
				
				JButton KnapPlus = new JButton("+");
				KnapPlus.addActionListener(new ActionListener() {
					public void actionPerformed(ActionEvent e) {
						Førstetal = Double.parseDouble(Tekstfelt.getText());
						Tekstfelt.setText(null);
						Operation="+";
					}
				});
				KnapPlus.setBounds(22+(236/4)*3, (13+44), (236/4), 44);
				Ramme.getContentPane().add(KnapPlus);
				
		//Linje 3
				//Indeholder Knap4, Knap5, Knap6 og KnapMinus
				
			
				//Knap 4 
				
				JButton Knap4 = new JButton("4");
				Knap4.addActionListener(new ActionListener() {
					public void actionPerformed(ActionEvent e) {
						valideringsmetode(Knap4.getText());
					}
				});
				Knap4.setBounds(22, (13+44*2), (236/4), 44);
				Ramme.getContentPane().add(Knap4);
				
				//Knap5
				
				JButton Knap5 = new JButton("5");
				Knap5.addActionListener(new ActionListener() {
					public void actionPerformed(ActionEvent e) {
						valideringsmetode(Knap5.getText());
					}
				});
				Knap5.setBounds(22+236/4, (13+44*2), (236/4), 44);
				Ramme.getContentPane().add(Knap5);
				
				//Knap6
				
				JButton Knap6 = new JButton("6");
				Knap6.addActionListener(new ActionListener() {
					public void actionPerformed(ActionEvent e) {
						valideringsmetode(Knap6.getText());
					}
				});
				Knap6.setBounds(22+(236/4)*2, (13+44*2), (236/4), 44);
				Ramme.getContentPane().add(Knap6);
				
				//KnapMinus
				
				JButton KnapMinus = new JButton("-");
				KnapMinus.addActionListener(new ActionListener() {
					public void actionPerformed(ActionEvent e) {
						Førstetal = Double.parseDouble(Tekstfelt.getText());
					}
				});
				KnapMinus.setBounds(22+(236/4)*3, (13+44*2), (236/4), 44);
				Ramme.getContentPane().add(KnapMinus);
				
				
		//Linje 4
				//Indeholder Knap1, Knap2, Knap3 og KnapGange
				
				//Knap1
				
				JButton Knap1 = new JButton("1");
				Knap1.addActionListener(new ActionListener() {
					public void actionPerformed(ActionEvent e) {
						valideringsmetode(Knap1.getText());
					}
				});
				Knap1.setBounds(22, (13+44*3), (236/4), 44);
				Ramme.getContentPane().add(Knap1);
				
				//Knap2
				
				JButton Knap2 = new JButton("2");
				Knap2.addActionListener(new ActionListener() {
					public void actionPerformed(ActionEvent e) {
						valideringsmetode(Knap2.getText());
					}
				});
				Knap2.setBounds(22+236/4, (13+44*3), (236/4), 44);
				Ramme.getContentPane().add(Knap2);
				
				//Knap3 
				
				JButton Knap3 = new JButton("3");
				Knap3.addActionListener(new ActionListener() {
					public void actionPerformed(ActionEvent e) {
						valideringsmetode(Knap3.getText());
					}
				});
				Knap3.setBounds(22+(236/4)*2, (13+44*3), (236/4), 44);
				Ramme.getContentPane().add(Knap3);
				
				//KnapGange 
				
				JButton KnapGange = new JButton("*");
				KnapGange.addActionListener(new ActionListener() {
					public void actionPerformed(ActionEvent e) {
						Førstetal = Double.parseDouble(Tekstfelt.getText());
						Tekstfelt.setText(null);
						Operation = "*";
					}
				});
				KnapGange.setBounds(22+(236/4)*3, (13+44*3), (236/4), 44);
				Ramme.getContentPane().add(KnapGange);
				
		//Linje 5
				//Indeholder KnapKomma, Knap0, KnapFortegn og KnapDivider
				
				//KnapKomma
				
				JButton KnapKomma = new JButton(".");
				KnapKomma.addActionListener(new ActionListener() {
					public void actionPerformed(ActionEvent e) {
						valideringsmetode(KnapKomma.getText());
					}
				});
				KnapKomma.setBounds(22, (13+44*4), (236/4), 44);
				Ramme.getContentPane().add(KnapKomma);
				
				//Knap0
				
				JButton Knap0 = new JButton("0");
				Knap0.addActionListener(new ActionListener() {
					public void actionPerformed(ActionEvent e) {
						valideringsmetode(Knap0.getText());
					}
				});
				Knap0.setBounds(22+236/4, (13+44*4), (236/4), 44);
				Ramme.getContentPane().add(Knap0);
				
				//KnapFortegn
				
				JButton KnapFortegn = new JButton("±");
				KnapFortegn.addActionListener(new ActionListener() {
					public void actionPerformed(ActionEvent e) {
						double OmvendtFortegnVærdi = Double.parseDouble(Tekstfelt.getText());
						OmvendtFortegnVærdi=OmvendtFortegnVærdi*(-1);
								Tekstfelt.setText(String.valueOf(OmvendtFortegnVærdi));
					}
				});
				KnapFortegn.setBounds(22+236/4*2, (13+44*4), (236/4), 44);
				Ramme.getContentPane().add(KnapFortegn);
			
				//KnapDivider
				
				JButton KnapDivider = new JButton("/");
				KnapDivider.addActionListener(new ActionListener() {
					public void actionPerformed(ActionEvent e) {
						Førstetal = Double.parseDouble(Tekstfelt.getText());
						Tekstfelt.setText(null);
						Operation = "/";
					}
				});
				KnapDivider.setBounds(22+(236/4)*3, (13+44*4), (236/4), 44);
				Ramme.getContentPane().add(KnapDivider);
				
		//Linje 6
				//Indeholder KnapSlet, KnapSletAlt, KnapProcent og KnapLigMed
		
				
				//KnapSlet
				
				JButton KnapSlet = new JButton("<-");
				KnapSlet.addActionListener(new ActionListener() {
					public void actionPerformed(ActionEvent e) {
						//Fjerner den sidste plads i Tekstfelt
						Tekstfelt.setText((Tekstfelt.getText()).substring(0,(Tekstfelt.getText()).length()-1));
					}
				});
				KnapSlet.setBounds(22, (13+44*5), (236/4), 44);
				Ramme.getContentPane().add(KnapSlet);
				
				//KnapSletAlt
				
				JButton KnapSletAlt = new JButton("C");
				KnapSletAlt.addActionListener(new ActionListener() {
					public void actionPerformed(ActionEvent e) {
						Tekstfelt.setText(null);
					}
				});
				KnapSletAlt.setBounds(22+236/4, (13+44*5), (236/4), 44);
				Ramme.getContentPane().add(KnapSletAlt);
				
				//KnapProcent
				
				JButton KnapProcent = new JButton("%");
				KnapProcent.addActionListener(new ActionListener() {
					public void actionPerformed(ActionEvent e) {
						Førstetal = Double.parseDouble(Tekstfelt.getText());
						Tekstfelt.setText(null);
						Operation = "%";				
					}
				});
				KnapProcent.setBounds(22+236/4*2, (13+44*5), (236/4), 44);
				Ramme.getContentPane().add(KnapProcent);
				
				//KnapLigmed
				
				JButton KnapLigMed = new JButton("=");
				KnapLigMed.addActionListener(new ActionListener() {
					public void actionPerformed(ActionEvent e) {
							
						Andettal = Double.parseDouble(Tekstfelt.getText());
						if (Operation == "+") {
							Tekstfelt.setText(String.valueOf(Førstetal+Andettal));
						}
						else if (Operation == "-") {
							Tekstfelt.setText(String.valueOf(Førstetal-Andettal));
						}
						else if (Operation == "*") {
							Tekstfelt.setText(String.valueOf(Førstetal*Andettal));
						}
						else if (Operation == "/") {
							Tekstfelt.setText(String.valueOf(Førstetal/Andettal));
						}
						/*else if (Operation == "^x") {
							Tekstfelt.setText(String.valueOf.(FørstetalAndettal)); 
						} */
					}
				});
				KnapLigMed.setBounds(22+236/4*3, (13+44*5), (236/4), 44);
				Ramme.getContentPane().add(KnapLigMed);
				
				
				
	}
}


