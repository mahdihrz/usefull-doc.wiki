
INPUT AND OUTPUT
Test Input:
5 5
1 2 N
LMLMLMLMM
3 3 E
MMRMMRMRRM
Expected Output:
1 3 N
5 1 E

COMMAND LINE:
The program will be runned with this command line:

 	java -jar rover.jar input.txt


Exo response Class Nasa & Grid & Direction :
 

import java.io.BufferedReader;
import java.io.FileReader;
import java.io.IOException;


public class Nasa {

	/**
	 * Main Function
	 * 
	 * @param args : one arg : file input path
	 * @throws Exception : wrong argument OR crash robots OR out of defined area  
	 */
	public static void main(String[] args) throws Exception {
		
		/****************************** Global Variables   ************************************/
		String fileName = args[0];
		Grid grid = null;
		
		//get parameters from command line
		if (args.length!=1 && args[0].isEmpty()){
			throw new Exception("expected a text file path in argument");
		}
		
		// Processing file
		BufferedReader br = null;
		Integer lineCounter = 0;
		
		// Reading file line by line
		try {

			String sCurrentLine;
			br = new BufferedReader(new FileReader(fileName));
			while ((sCurrentLine = br.readLine()) != null) {
				
				lineCounter++;
				
				//1st line : init x y grid
				if (lineCounter == 1){
					String[] entries = sCurrentLine.split(" " );
					grid = new Grid(Integer.valueOf(entries[0]), Integer.valueOf(entries[1]));
				}
				
				// set robot init position
				if (lineCounter>1 && ((lineCounter-1) % 2) == 1){
					String[] entries = sCurrentLine.split(" " );
					Robot r = new Robot(Integer.valueOf(entries[0]), Integer.valueOf(entries[1]), Direction.valueOf(entries[2]));
					grid.addRobot(r);
					//robot's number (lineCounter-1) / 2
				}
				
				// Set robot's movements
				if (lineCounter>1 && ((lineCounter-1) % 2) == 0){
					grid.getRobot(((lineCounter-1) / 2) - 1).setMvts(sCurrentLine);
				}
			}
			
			// Move robots one by one
			for (int j = 0; j<grid.getRobotsNumber(); j++){
				for (int i = 0; i < grid.getRobot(j).getMvts().length(); i++){
					grid.moveRobot(j, grid.getRobot(j).getMvts().substring(i, i+1));
				}
			}
			
			//show result
			showTxt(grid.printOutput());

		} catch (IOException e) {
			e.printStackTrace();
		} finally {
			try {
				if (br != null)br.close();
			} catch (IOException ex) {
				ex.printStackTrace();
			}
		}
		

	}
	
	/*************   Utils functions    ***************/

	private static void showTxt(String txt){
		System.out.println(txt);
	}

}


import java.util.ArrayList;


/**
 * Class representing the grid
 * 
 * @author mahdi harzallah
 *
 */
public class Grid {

	//grid limit
	private Integer xMax,yMax;
	//robots on the grid
	ArrayList<Robot> robots = new ArrayList<Robot>();

	public Grid(Integer xMax, Integer yMax){
		this.xMax = xMax;
		this.yMax = yMax;
	}
	
	public void addRobot(Robot robot){
		this.robots.add(robot);
	}
	
	public Robot getRobot(Integer index){
		return robots.get(index);
	}
	
	public int getRobotsNumber(){
		return robots.size();
	}
	
	/**
	 * Update Robot's pos after movement
	 * @param robotNbr
	 * @param direction
	 * @throws Exception : if out of grid or crash with other robot
	 */
	public void moveRobot(int robotNbr, String direction) throws Exception{
		Robot r = robots.get(robotNbr);
		
		//if L OR R change direction | if M change position
		if ("L".equals(direction)){
			r.setDirection(r.getDirection().previous());
		}else if ("R".equals(direction)){
			r.setDirection(r.getDirection().next());
		}else if ("M".equals(direction)){

			Direction actualDir = r.getDirection();
			Integer newX, newY;
			newX = r.getX();
			newY = r.getY();
			
			//calculate the new position
			if (actualDir.equals(Direction.N)){
				newY++;
			} else if (actualDir.equals(Direction.S)) {
				newY--;
			} else if (actualDir.equals(Direction.W)) {
				newX--;
			} else if (actualDir.equals(Direction.E)){
				newX++;
			}
			
			//check new position is not out of the grid
			if (!isInGrid(newX, newY)){
				throw new Exception("Robot n° " + robotNbr +  "is going our of area!");
			}
			//check if it is a free position
			if (!isFreePosition(newX, newY, robotNbr)){
				throw new Exception("Robot n° " + robotNbr +  " will crash with onether one !");
			}
			
			//if everything is ok, change the robot position
			r.setX(newX);r.setY(newY);
		}
	}
	
	/**
	 *  
	 * @return String every robot's final position and direction
	 */
	public String printOutput(){
		StringBuilder sb = new StringBuilder();
		for (Robot r : robots){
			sb.append(r.getX() + " " + r.getY() + " " + r.getDirection().name());
			sb.append(System.getProperty("line.separator"));
		}
		
		return sb.toString();
	}
	
	/**
	 * @param x : the new robot's x
	 * @param y : the new robot's y
	 * @param robotNbr : the robot's number
	 * @return if a free position
	 */
	private boolean isFreePosition(Integer x, Integer y, Integer robotNbr){
		for (int i = 0; i<robots.size();i++){
			// do not check if it's the same robot
			if(robotNbr != i){
				Robot r = robots.get(i);
				if (r.getX().equals(x) && r.getY().equals(y)){
					return false;
				}
			}
		}
		return true;
	}
	
	/**
	 * @param x : coordinate
	 * @param y : coordinate
	 * @return if in the grid
	 */
	private boolean isInGrid(Integer x, Integer y){
		return ((x <= xMax) && (y <= yMax) && (x >= 0) && (y >= 0));
	}
	
	
	
	/********************Setters & Getters **********************/
	
	public Integer getxMax() {
		return xMax;
	}

	public void setxMax(Integer xMax) {
		this.xMax = xMax;
	}

	public Integer getyMax() {
		return yMax;
	}

	public void setyMax(Integer yMax) {
		this.yMax = yMax;
	}

	
}


//(N)orth, (S)outh, (E)ast, (W)est
public enum Direction {
	N("North"), E("East"), S("South"), W("West");

	private String abreviation;
	
	private Direction(String dir) {
		this.abreviation = dir;
	}
	
	public String getAbreviation(){
		return this.abreviation;
	}
	
	/**
	 * @return direction after clock orientation
	 */
	public Direction next(){
		return (Direction.values()[(this.ordinal() + 1) % Direction.values().length]);
	}
	
	/**
	 * @return direction after inverse clock orientation 
	 */
	public Direction previous(){
		
		if (this.ordinal() == 0){
			return Direction.values()[Direction.values().length - 1];
		}else{
			return (Direction.values()[(this.ordinal() - 1) % Direction.values().length]);
		}
	}
}


public class Robot {
	
	//coordinate Robot on the grid
	private Integer x,y;
	
	private Direction direction;
	
	private String mvts;
	
	
	public Robot(Integer initX, Integer initY, Direction direction){
		this.x = initX;
		this.y = initY;
		this.setDirection(direction);
	}

	public Integer getX() {
		return x;
	}

	public void setX(Integer x) {
		this.x = x;
	}

	public Integer getY() {
		return y;
	}

	public void setY(Integer y) {
		this.y = y;
	}

	public Direction getDirection() {
		return direction;
	}

	public void setDirection(Direction direction) {
		this.direction = direction;
	}

	public String getMvts() {
		return mvts;
	}

	public void setMvts(String mvts) {
		this.mvts = mvts;
	}

}
