
public class LoginConditionDAO {
	
	public int checklogin(String txtUserID,String txtPassword) {
		DBConnect connectDB = new DBConnect();
		Connection conn = null;
		PreparedStatement ps = null;
		ResultSet rs = null;
		try {
			conn = connectDB.getConnection();
			String sql = "SELECT COUNT(*) AS CNT FROM MSTUSER WHERE USERID=? AND PASSWORD=?";
			System.out.println(sql);
			
			ps = conn.prepareStatement(sql);
			ps.setString(1, txtUserID);
			ps.setString(2, txtPassword);
			rs = ps.executeQuery();
			rs.next();
			int cnt = rs.getInt("CNT");
			System.out.println(cnt);
			if(cnt == 1) {
				return 1;
			}
		} catch (Exception e) {
			e.printStackTrace();
		}
		return 2;
	}
	public static void main(String[] args) {
		LoginConditionDAO lo = new LoginConditionDAO();
		int a = lo.checklogin("116", "2323");
				System.out.println(a);
	}
}





public class LoginDAO {
	
	public User getusername(String txtUserID, String txtPassword) {
		DBConnect connectDB = new DBConnect();
		Connection conn = null;
		PreparedStatement ps = null;
		ResultSet rs = null;
		try {
			conn = connectDB.getConnection();
			String sql = "SELECT USERNAME FROM MSTUSER WHERE USERID=? AND PASSWORD=?";
			System.out.println(sql);
			
			ps = conn.prepareStatement(sql);
			ps.setString(1, txtUserID);
			ps.setString(2, txtPassword);
			rs = ps.executeQuery();
			if (rs.next()) {
				User user = new User();
				user.setTxtUsername(rs.getString(1));
				return user;
			}

		} catch (Exception e) {
			e.printStackTrace();
		}
		return null;
	}
}

package action;

import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
import javax.servlet.http.HttpSession;

import logic.LoginLogic;



public class LoginAction extends Action {
	// STATIC VALUE
	private static final String SUCCESS = "success";
	private static final String FAILURE = "failure";

	public ActionForward execute(ActionMapping mapping, ActionForm form,
			HttpServletRequest request, HttpServletResponse response) {

		// Cast LoginActionForm
		LoginForm loginform = (LoginForm) form;
		// Declare Struts Session
		HttpSession session = request.getSession();
				
		// DTO - User - Username
		User user = new User();

		// Getting userid and password from the user
		String txtUserID = loginform.getTxtUserID();
		String txtPassword = loginform.getTxtPassword();
		
		// Declare Action Message
		ActionMessages errors = new ActionMessages();

		// Conditional - Button CLEAR
		if ("Clear".equals(loginform.getBtnClear())) {
			System.out.println(loginform.getBtnClear());
			loginform.reset(mapping, request);
		}
		
		// Conditional - Button LOGIN
		if ("Login".equals(loginform.getBtnLogin())) {
			// REMOVE TESTCASE
			System.out.println(txtUserID);
			System.out.println(txtPassword);
			System.out.println(loginform.getBtnLogin());

			// if user not enter - userid
			if (loginform.getTxtUserID() == ""
					|| loginform.getTxtPassword() == null) {
				errors.add("lblErrorMessage", new ActionMessage("userid.not.entered"));

				// if user not enter - password
			} else if (loginform.getTxtPassword() == null
					|| loginform.getTxtPassword() == "") {
				errors.add("lblErrorMessage", new ActionMessage("password.not.entered"));

				// user input done - check CNT # 1 - login error
			} else {
				// Declare login logic
				LoginLogic logic = new LoginLogic();
				if (logic.loginLogic(txtUserID, txtPassword) != 1) {
					errors.add("lblErrorMessage", new ActionMessage("login.error"));
				}
			}
			
			// save errors action
			saveErrors(request, errors);
			// return username and mapping success - if errors is empty
			if (errors.isEmpty()) {
				// Declare loginlogic
				LoginLogic logic = new LoginLogic();
				// Calling methid getusernameLogic()
				user = logic.getusernameLogic(txtUserID, txtPassword);
				// Set attribute
				session.setAttribute("TxtUsername", user.getTxtUsername());
				return mapping.findForward(SUCCESS);

			}
		}
		return mapping.findForward(FAILURE);
	}

}


