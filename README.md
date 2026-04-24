# -Best-Time-to-Buy-and-Sell-Stock
Given an array prices[] where prices[i] represents the stock price on the i-th day, find the maximum profit you can achieve by choosing a single day to buy one stock and a different future day to sell it. If no profit is possible, return 0.
public class Solution {
    public int maxProfit(int[] prices) {
        int minPrice = Integer.MAX_VALUE;
        int maxProfit = 0;

        for (int price : prices) {
            if (price < minPrice) {
                minPrice = price;
            } else {
                maxProfit = Math.max(maxProfit, price - minPrice);
            }
        }

        return maxProfit;
    }
}
