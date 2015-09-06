main.c

/* ************************************************************************** */
/*                                                                            */
/*                                                        :::      ::::::::   */
/*   main.c                                             :+:      :+:    :+:   */
/*                                                    +:+ +:+         +:+     */
/*   By: mpressen <mpressen@student.42.fr>          +#+  +:+       +#+        */
/*                                                +#+#+#+#+#+   +#+           */
/*   Created: 2015/09/06 11:10:33 by mpressen          #+#    #+#             */
/*   Updated: 2015/09/06 21:24:31 by mpressen         ###   ########.fr       */
/*                                                                            */
/* ************************************************************************** */

void	colle03(int x, int y);

int		main(void)
{
	colle03(5, 5);
	return (0);
}

ft_putchar:

/* ************************************************************************** */
/*                                                                            */
/*                                                        :::      ::::::::   */
/*   ft_putchar.c                                       :+:      :+:    :+:   */
/*                                                    +:+ +:+         +:+     */
/*   By: mpressen <mpressen@student.42.fr>          +#+  +:+       +#+        */
/*                                                +#+#+#+#+#+   +#+           */
/*   Created: 2015/09/06 11:14:47 by mpressen          #+#    #+#             */
/*   Updated: 2015/09/06 12:26:13 by mpressen         ###   ########.fr       */
/*                                                                            */
/* ************************************************************************** */

#include <unistd.h>

void	ft_putchar(char c)
{
	write(1, &c, 1);
}

colle-03.c:

/* ************************************************************************** */
/*                                                                            */
/*                                                        :::      ::::::::   */
/*   colle-03.c                                         :+:      :+:    :+:   */
/*                                                    +:+ +:+         +:+     */
/*   By: mpressen <mpressen@student.42.fr>          +#+  +:+       +#+        */
/*                                                +#+#+#+#+#+   +#+           */
/*   Created: 2015/09/06 15:45:47 by mpressen          #+#    #+#             */
/*   Updated: 2015/09/06 22:40:08 by mpressen         ###   ########.fr       */
/*                                                                            */
/* ************************************************************************** */

void	ft_putchar(char c);

void	ft_condition(int x, int y, int line, int car)
{
	if ((line == 0 && car == 0) || (line == y && car == 0))
	{
		ft_putchar('A');
	}
	else if ((line == 0 && car == x) || (line == y && car == x))
	{
		ft_putchar('C');
	}
	else if ((line > 0 && line < y) && (car > 0 && car < x))
	{
		ft_putchar(' ');
	}
	else
	{
		ft_putchar('B');
	}
}

void	colle03(int x, int y)
{
	int line;
	int car;

	line = 0;
	x--;
	y--;
	while (line <= y)
	{
		car = 0;
		while (car <= x)
		{
			ft_condition(x, y, line, car);
			car++;
		}
		line++;
		if ((x + 1) != 0)
		{
			ft_putchar('\n');
		}
	}
}